## `mariadb:11-ubi`

```console
$ docker pull mariadb@sha256:d52f46ab01c6377288d9c28f995d6c55a3522d8519e1605fe6457a357b41faa2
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
$ docker pull mariadb@sha256:17d4ac6ec2b4c2085ac5e351451fa1350fc61b580a55d094adfd105e0c565aad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.1 MB (170149407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ae6eb19a9571bfce583d0ce5284723b94ecc9c4975100f320790241b398dd14`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:13:56 GMT
ENV container oci
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:5cb7687a39a4f280dc8c2ce6e026908ea98f028aa988955d5b8b49ed31713e4f in /      
# Tue, 08 Dec 2026 18:13:57 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:13:57 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:13:27Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:13:27Z" "architecture"="x86_64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:13:27Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:26:31 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Thu, 10 Dec 2026 00:26:35 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Thu, 10 Dec 2026 00:26:35 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:26:35 GMT
ENV GOSU_VERSION=1.20
# Thu, 10 Dec 2026 00:26:41 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 00:26:41 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Thu, 10 Dec 2026 00:26:41 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Thu, 10 Dec 2026 00:26:41 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Thu, 10 Dec 2026 00:26:41 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Thu, 10 Dec 2026 00:26:41 GMT
ARG MARIADB_VERSION=11.8.10
# Thu, 10 Dec 2026 00:26:41 GMT
ENV MARIADB_VERSION=11.8.10
# Thu, 10 Dec 2026 00:27:11 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Thu, 10 Dec 2026 00:27:11 GMT
VOLUME [/var/lib/mysql]
# Thu, 10 Dec 2026 00:27:11 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Thu, 10 Dec 2026 00:27:11 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Thu, 10 Dec 2026 00:27:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 00:27:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 00:27:11 GMT
USER mysql
# Thu, 10 Dec 2026 00:27:11 GMT
EXPOSE map[3306/tcp:{}]
# Thu, 10 Dec 2026 00:27:11 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:ebee5880e3eb43ee6b4a396e31b35497ee9a5c1e459700e364367e59580cc002`  
		Last Modified: Tue, 08 Dec 2026 19:57:07 GMT  
		Size: 40.6 MB (40649531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe07dd82cc5bbdeaf4f967df19791e66134fc1d8b534480601fde06e98b12c62`  
		Last Modified: Thu, 10 Dec 2026 00:27:32 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08af5f889952e1154b60a1133a6f965c88e435a2feb22436728197b103bb9bdc`  
		Last Modified: Thu, 10 Dec 2026 00:27:32 GMT  
		Size: 2.0 MB (1979908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:200c82f15d9f74ae9bf2b40cd6d57971fc1cba6823205b41b365904e3403804e`  
		Last Modified: Thu, 10 Dec 2026 00:27:32 GMT  
		Size: 8.3 MB (8317885 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8610b9e4be11020fdc3f42accfc0048082cdf94dcb3404c11b59a1f0bed5962c`  
		Last Modified: Thu, 10 Dec 2026 00:27:32 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c2d79fb3f6140ddc7223e2eaaa2011c4b8e2e84b07d6ccea692d4917a9ddcd9`  
		Last Modified: Thu, 10 Dec 2026 00:27:33 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b39854639c23d4e1ff35f1f5e06a8507fee815ae3f00fc70c1d04e6eb89209c`  
		Last Modified: Thu, 10 Dec 2026 00:27:36 GMT  
		Size: 119.2 MB (119188344 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1742c107b4e29713c58612925782aae4296042fbd539f18edc57db85669e4d79`  
		Last Modified: Thu, 10 Dec 2026 00:27:34 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbb01f3bc3313b771a2da173624ad163cfd389b83fca0d4dc8b3fef8c4887901`  
		Last Modified: Thu, 10 Dec 2026 00:27:34 GMT  
		Size: 4.2 KB (4215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a220dd2cec37cdfc1cb526e7175ffe6015306ca5bdfd8a719fc7fc8e15161a41`  
		Last Modified: Thu, 10 Dec 2026 00:27:34 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:ed46ef7962e456d7bdc446109cbc8e53650e1d7d0abd38b36cc96c69c6c87ff7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5078206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:337503a5b3cad8c7d5d4b915c784ee4319953b0f5dd694142d1df4ba1f4637a9`

```dockerfile
```

-	Layers:
	-	`sha256:1124b59540b1808960a8740c1cbd6bb32aa45effcd2f1bb87f270b851fd1d5e4`  
		Last Modified: Thu, 10 Dec 2026 00:27:32 GMT  
		Size: 5.0 MB (5044554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1e395ef63014c0e97f142d3c8307f2abb7e233ca842b21df696fd204a4c5fa7`  
		Last Modified: Thu, 10 Dec 2026 00:27:32 GMT  
		Size: 33.7 KB (33652 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-ubi` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:219e073c60fb18830d6783820bdc537f84b4db69064548094b5d914f21d8b691
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.1 MB (165111907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e70e6b1224a43afdd6dc82241d64fb2b5f787aa986beed0906572a246279beb`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:14:40 GMT
ENV container oci
# Tue, 08 Dec 2026 18:14:41 GMT
COPY dir:f5a3aae24c08550af393737d50e96520b856fa6947ae3d98a53ff3eddbb6169e in /      
# Tue, 08 Dec 2026 18:14:41 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:14:41 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:14:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:14:06Z" "architecture"="aarch64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:14:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:51 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Thu, 10 Dec 2026 00:25:54 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Thu, 10 Dec 2026 00:25:54 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:25:54 GMT
ENV GOSU_VERSION=1.20
# Thu, 10 Dec 2026 00:25:59 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 00:25:59 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Thu, 10 Dec 2026 00:25:59 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Thu, 10 Dec 2026 00:25:59 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Thu, 10 Dec 2026 00:25:59 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Thu, 10 Dec 2026 00:25:59 GMT
ARG MARIADB_VERSION=11.8.10
# Thu, 10 Dec 2026 00:25:59 GMT
ENV MARIADB_VERSION=11.8.10
# Thu, 10 Dec 2026 00:26:28 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Thu, 10 Dec 2026 00:26:28 GMT
VOLUME [/var/lib/mysql]
# Thu, 10 Dec 2026 00:26:28 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Thu, 10 Dec 2026 00:26:28 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Thu, 10 Dec 2026 00:26:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 00:26:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 00:26:28 GMT
USER mysql
# Thu, 10 Dec 2026 00:26:28 GMT
EXPOSE map[3306/tcp:{}]
# Thu, 10 Dec 2026 00:26:28 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:5807e83d29b1b099bfb5003e045751f7de41d3e88fa0a9a87651009611a48a7d`  
		Last Modified: Wed, 09 Dec 2026 00:14:09 GMT  
		Size: 38.7 MB (38713391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:558e49d743e98673ffb1c58967490c21c7f177b19e20b8f214a8bd3d7bc47315`  
		Last Modified: Thu, 10 Dec 2026 00:26:49 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:248d2d44c7aa1e22f6244c3d694c974ddf13d02cb2020f34dcea19041be03e00`  
		Last Modified: Thu, 10 Dec 2026 00:26:49 GMT  
		Size: 2.0 MB (1969672 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2409f57eef9cb6500eb018dc5822b5215893174200f12946aed4f61a7ff4b4be`  
		Last Modified: Thu, 10 Dec 2026 00:26:49 GMT  
		Size: 7.1 MB (7079771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d676e789b7274efc62cba8833bce2a0c17f17e770e73ada62a3bf0a5f2e40fff`  
		Last Modified: Thu, 10 Dec 2026 00:26:49 GMT  
		Size: 298.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46cd4cdde5ff80bc8558b9af6e9456d677b9461ff39ae219a6889f9ef94ab6bc`  
		Last Modified: Thu, 10 Dec 2026 00:26:50 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:defe2d6d2fc72b769478f95288065e817b07551252a37e8ca4e305e28a674d34`  
		Last Modified: Thu, 10 Dec 2026 00:26:53 GMT  
		Size: 117.3 MB (117335337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a1a9f54b373ed73262d595c5272ed080771ffb89e70f11f45db9ecd3b42a113`  
		Last Modified: Thu, 10 Dec 2026 00:26:50 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b44df554b2fbcf1925c2261b87d05796c826e9646661a583b2b18f12c69977`  
		Last Modified: Thu, 10 Dec 2026 00:26:50 GMT  
		Size: 4.2 KB (4216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42d09091ad22f24721530d97c4dd4eb26a7f4db8d062ce748ef47ced390e5349`  
		Last Modified: Thu, 10 Dec 2026 00:26:51 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:b464748f8b2088e66f4091a1797f7e8805447e46206efbe65faffeda09192fa1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5075402 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e47c6fe4ba8c3b8de3851a69ff539e3654fddb6b8d242b4579f09b807c2b972`

```dockerfile
```

-	Layers:
	-	`sha256:2ba33b35f2835672b9f03f26c7b5a9e4d93799fd7c375ac048e483c1c0543349`  
		Last Modified: Thu, 10 Dec 2026 00:26:49 GMT  
		Size: 5.0 MB (5041583 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:068d3051fa939c0dec13cccf9bde4041c3e7eedf55cec1f23547c43ef1416a29`  
		Last Modified: Thu, 10 Dec 2026 00:26:48 GMT  
		Size: 33.8 KB (33819 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-ubi` - linux; ppc64le

```console
$ docker pull mariadb@sha256:6810593b55306fbdb0d57871cb3a8fa955a8e2d6e03e718d5fe3aea5a0dc3495
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.3 MB (182282486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3383d41a70d382e10344dccbaabd9ed345af1f96e0467f303f703e3427ee80f0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 19:15:38 GMT
ENV container oci
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:4c6e3d040b3fbf16dfff0efbe1ff05900d822187f2e3f12e8152db5e947483de in /      
# Tue, 08 Dec 2026 19:15:39 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 19:15:39 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:c5186c921f11c44aed5af77515263c2cc9d38b51a464263acd8ee3d4e40f1832 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:c5186c921f11c44aed5af77515263c2cc9d38b51a464263acd8ee3d4e40f1832 in /root/buildinfo/      
# Tue, 08 Dec 2026 19:15:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T19:15:08Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T19:15:08Z" "architecture"="ppc64le" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T19:15:08Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:27:21 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Thu, 10 Dec 2026 00:27:26 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Thu, 10 Dec 2026 00:27:26 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:27:26 GMT
ENV GOSU_VERSION=1.20
# Thu, 10 Dec 2026 00:27:34 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 00:27:34 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Thu, 10 Dec 2026 00:27:35 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Thu, 10 Dec 2026 00:27:35 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Thu, 10 Dec 2026 00:27:35 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Thu, 10 Dec 2026 00:27:35 GMT
ARG MARIADB_VERSION=11.8.10
# Thu, 10 Dec 2026 00:27:35 GMT
ENV MARIADB_VERSION=11.8.10
# Thu, 10 Dec 2026 00:28:25 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Thu, 10 Dec 2026 00:28:25 GMT
VOLUME [/var/lib/mysql]
# Thu, 10 Dec 2026 00:28:27 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Thu, 10 Dec 2026 00:28:30 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Thu, 10 Dec 2026 00:28:31 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 00:28:31 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 00:28:31 GMT
USER mysql
# Thu, 10 Dec 2026 00:28:31 GMT
EXPOSE map[3306/tcp:{}]
# Thu, 10 Dec 2026 00:28:31 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:441618a76a1a0fae25348a7ba3a576bba9ec03d1309b72d7e8697f83d5818202`  
		Last Modified: Wed, 09 Dec 2026 00:14:19 GMT  
		Size: 45.0 MB (45039336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2605d1c5209344983a32d27c1662a17e88cd9b94a4bbea57d3b0a4ef8f4bb901`  
		Last Modified: Thu, 10 Dec 2026 00:29:21 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbe5c8e12fed6555e1623d8cf63135fb345f8ec4036d767af417e6e418c28a7b`  
		Last Modified: Thu, 10 Dec 2026 00:29:21 GMT  
		Size: 2.0 MB (1961869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d8a19e7a9e19fa50a1dd78640d5fda444043dd818333d21f46547616d300f2b`  
		Last Modified: Thu, 10 Dec 2026 00:29:21 GMT  
		Size: 7.1 MB (7070521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60330b9bc06b20eeffdeeb48c14dd1c2c8fc1b09dd5f2f85b7fec3982475c739`  
		Last Modified: Thu, 10 Dec 2026 00:29:23 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2edf7a62f2cb6d66d272550c3b868bed1204e3b790c6358ec7deca6e342c03be`  
		Last Modified: Thu, 10 Dec 2026 00:29:23 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9c2efe3d49058bb9ed63ae49398f06a1f63443ba2f1770554f828436ecaff`  
		Last Modified: Thu, 10 Dec 2026 00:29:27 GMT  
		Size: 128.2 MB (128197011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3f2b988279dadb75eaa69e20fc470808809c952de1dca5bbcc74873aaf50f2c`  
		Last Modified: Thu, 10 Dec 2026 00:29:23 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e94993b14efdb3c67141388c0086078e779f30b6443a11dd833b9450fd365f1`  
		Last Modified: Thu, 10 Dec 2026 00:29:24 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18294f84d7122a0a5bace91ecc845065b2036b47c433a6d0107f3f85dc6b0c79`  
		Last Modified: Thu, 10 Dec 2026 00:29:24 GMT  
		Size: 8.5 KB (8495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:b166d2fbf4d39032d926937407e581232039a992af8556618a981ff848996752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5070796 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02d01ef8e7e9b4cc8d897ea9b721924eab8b95d1d3e03a4595a096f149a3ad01`

```dockerfile
```

-	Layers:
	-	`sha256:5d1db8c212f52f19c0e266724e1c4e8056fe3b44ca124199a2d7ae3becaba13d`  
		Last Modified: Thu, 10 Dec 2026 00:29:23 GMT  
		Size: 5.0 MB (5037088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4559361540137045687582140b01f73805dfd619925c76fc3140d021e082ef87`  
		Last Modified: Thu, 10 Dec 2026 00:29:23 GMT  
		Size: 33.7 KB (33708 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-ubi` - linux; s390x

```console
$ docker pull mariadb@sha256:15161b84c08c196923a21ba85ec09680a2bf15de8dab79ad5df4df822201b889
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.0 MB (166991240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d49aabd793a30eb5e0dd991dfa8e983203fa18cc540f0f4de1d40af4b10e8a4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:50:05 GMT
ENV container oci
# Tue, 08 Dec 2026 18:50:06 GMT
COPY dir:ae1f5dfd8765e0e279345e91a38ee3da73feda35e78b01248513e8bddf304b59 in /      
# Tue, 08 Dec 2026 18:50:06 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:50:07 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:50:07 GMT
COPY dir:c52bd8d999c7440deefe722552a1b0ca2645e9053f0fa0abc2014cb3506a2dee in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:50:07 GMT
COPY dir:c52bd8d999c7440deefe722552a1b0ca2645e9053f0fa0abc2014cb3506a2dee in /root/buildinfo/      
# Tue, 08 Dec 2026 18:50:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:49:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:49:06Z" "architecture"="s390x" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:49:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:24:35 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Thu, 10 Dec 2026 00:24:38 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Thu, 10 Dec 2026 00:24:38 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:24:38 GMT
ENV GOSU_VERSION=1.20
# Thu, 10 Dec 2026 00:24:42 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 00:24:43 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Thu, 10 Dec 2026 00:24:43 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Thu, 10 Dec 2026 00:24:43 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Thu, 10 Dec 2026 00:24:43 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Thu, 10 Dec 2026 00:24:43 GMT
ARG MARIADB_VERSION=11.8.10
# Thu, 10 Dec 2026 00:24:43 GMT
ENV MARIADB_VERSION=11.8.10
# Thu, 10 Dec 2026 00:25:39 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Thu, 10 Dec 2026 00:25:39 GMT
VOLUME [/var/lib/mysql]
# Thu, 10 Dec 2026 00:25:40 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Thu, 10 Dec 2026 00:25:40 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Thu, 10 Dec 2026 00:25:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 00:25:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 00:25:40 GMT
USER mysql
# Thu, 10 Dec 2026 00:25:40 GMT
EXPOSE map[3306/tcp:{}]
# Thu, 10 Dec 2026 00:25:40 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:a3b8c5a3d01ad9dbab90c526519709f86d344f63051b734432794f5424efb669`  
		Last Modified: Wed, 09 Dec 2026 00:14:14 GMT  
		Size: 38.7 MB (38680255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68ca6f3562e250bfe82a61beb022c1c52ede84af878428293d0e8629c70f3a0b`  
		Last Modified: Thu, 10 Dec 2026 00:26:18 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0353c34031bc06c1f4fe29116e8072225277f8f717cbde7eea6749a1802f73f5`  
		Last Modified: Thu, 10 Dec 2026 00:26:18 GMT  
		Size: 2.0 MB (1985024 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2d068b3a25521f5fa8311257dd6df8ac26a22444c7b6f3b3eacd105fec0902d`  
		Last Modified: Thu, 10 Dec 2026 00:26:19 GMT  
		Size: 7.1 MB (7077887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6be8600cf8edc21a91a81b8102ac2db53c2ae18031f79039297f675a8b80836c`  
		Last Modified: Thu, 10 Dec 2026 00:26:18 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff8775da47d92bc3885f8f4173377f22bd464f30bc2111ba14824289bbb18ab`  
		Last Modified: Thu, 10 Dec 2026 00:26:19 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aea10a68805fef0ec3d4d9b32727b8cfdc3df002a8d91a072a741c6b487b72ee`  
		Last Modified: Thu, 10 Dec 2026 00:26:22 GMT  
		Size: 119.2 MB (119234328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a13b58947f7920159b0aa6b88091f9d3a37aa21e8c200ee9a0b885881005a33b`  
		Last Modified: Thu, 10 Dec 2026 00:26:20 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98b825b9367ace4d43cf2447a47cda51a87a7d33cceeef117a0f047c91a0adae`  
		Last Modified: Thu, 10 Dec 2026 00:26:20 GMT  
		Size: 4.2 KB (4216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7079c7e09c6ed181803a284ab3ad20d751ba8152da4aee39f53c679bf55ce9f0`  
		Last Modified: Thu, 10 Dec 2026 00:26:20 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:90d014937b5c6df0e56b2e999be3657486df19cbc2440d6f6dbea97694a2e27a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5065158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e874f7adcc3bf434e834599a27686cadd063a3872c9331ae927131cb26d943e`

```dockerfile
```

-	Layers:
	-	`sha256:92cf66c938571a81f0faf4735875125385b5c833bcb971f03029f7c02a6a00a8`  
		Last Modified: Thu, 10 Dec 2026 00:26:18 GMT  
		Size: 5.0 MB (5031506 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b0701da109a86aa081c490bd8d4585bd2ebb60751fd8841783c58fca15ce33f`  
		Last Modified: Thu, 10 Dec 2026 00:26:17 GMT  
		Size: 33.7 KB (33652 bytes)  
		MIME: application/vnd.in-toto+json
