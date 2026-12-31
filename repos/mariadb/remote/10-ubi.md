## `mariadb:10-ubi`

```console
$ docker pull mariadb@sha256:796f42324a6db5a27269690f70791b64911fd7fe329f137daba1f23ccb31f6d4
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

### `mariadb:10-ubi` - linux; amd64

```console
$ docker pull mariadb@sha256:38641d6e7a50d374f35a466d7d8b52ce52f96a3a8786f326a5a1c6706d9fe112
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.0 MB (165965826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e6ecd88f9c4d8e95646a26726333592c1c98de7ec880d00661e71414c4dd279`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:29:38 GMT
ENV container oci
# Thu, 17 Dec 2026 08:29:39 GMT
COPY dir:57fc1d144984b8b54218bc8ba1b9669482a2a80ed89df3e0a983771dd11124e5 in /      
# Thu, 17 Dec 2026 08:29:39 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:29:39 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:29:40 GMT
COPY dir:3f305fdd4035f4064d031ea66c9e7d67b7a56da1d45cc4aaa395ab31f6f7abdd in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:29:40 GMT
COPY dir:3f305fdd4035f4064d031ea66c9e7d67b7a56da1d45cc4aaa395ab31f6f7abdd in /root/buildinfo/      
# Thu, 17 Dec 2026 08:29:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:28:39Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:28:39Z" "architecture"="x86_64" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:28:39Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Mon, 28 Dec 2026 09:48:32 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Mon, 28 Dec 2026 09:48:34 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Mon, 28 Dec 2026 09:48:34 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Mon, 28 Dec 2026 09:48:34 GMT
ENV GOSU_VERSION=1.20
# Mon, 28 Dec 2026 09:48:37 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 28 Dec 2026 09:48:37 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Mon, 28 Dec 2026 09:48:37 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Mon, 28 Dec 2026 09:48:37 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=10.11.20 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Mon, 28 Dec 2026 09:48:37 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Mon, 28 Dec 2026 09:48:37 GMT
ARG MARIADB_VERSION=10.11.20
# Mon, 28 Dec 2026 09:48:37 GMT
ENV MARIADB_VERSION=10.11.20
# Mon, 28 Dec 2026 09:49:00 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Mon, 28 Dec 2026 09:49:00 GMT
VOLUME [/var/lib/mysql]
# Mon, 28 Dec 2026 09:49:01 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 28 Dec 2026 09:49:01 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Mon, 28 Dec 2026 09:49:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 09:49:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 09:49:01 GMT
USER mysql
# Mon, 28 Dec 2026 09:49:01 GMT
EXPOSE map[3306/tcp:{}]
# Mon, 28 Dec 2026 09:49:01 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07b2681ca052ca7cf8e56d8f9ffd2dfd7d47e812a60bc5385e15a8fbaf650f11`  
		Last Modified: Mon, 28 Dec 2026 09:49:25 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deb33d51db82a1b488fd616b769cf73205b6a44a19f4dcdec08c7c850b67334f`  
		Last Modified: Mon, 28 Dec 2026 09:49:25 GMT  
		Size: 2.1 MB (2058613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3738e7ef7078b97fddbff2508b71da9677c1e131ae4bef75471400ee443ed9d`  
		Last Modified: Mon, 28 Dec 2026 09:49:25 GMT  
		Size: 8.3 MB (8311437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f37b60eb16cd18e6a450b447e57dc1e211e761079d9a98b33e2ab652b33a411e`  
		Last Modified: Mon, 28 Dec 2026 09:49:25 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c40c6efe1918177561083f9abc1fbd8f78cc999bbaa98110b763014797a44ceb`  
		Last Modified: Mon, 28 Dec 2026 09:49:26 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d302a8414cac818fa6313b498fe7ebbf51b991fbb3225f76460943a48509e8d4`  
		Last Modified: Mon, 28 Dec 2026 09:49:29 GMT  
		Size: 115.0 MB (114952767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c30189f0da5dae1985409003adddb4ff0268d2e304b8c85d891108c5f22c20d`  
		Last Modified: Mon, 28 Dec 2026 09:49:26 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc9b4c19bd6a12128d9f79f3d55a54b4cd0636fa0ce3fdd5d9b03b804b8f814`  
		Last Modified: Mon, 28 Dec 2026 09:49:27 GMT  
		Size: 4.2 KB (4197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63580cf1c2c9bbe395fb175ecdd66c15d57e30bbb30548d50b390c75478a00cd`  
		Last Modified: Mon, 28 Dec 2026 09:49:27 GMT  
		Size: 8.5 KB (8457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:8b10d8ba837666990533ddb4dd997c5f98c736ca29dcf6ab2ac34ca2d9ec7d84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4823150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd3a91d7d3b1ab2af9f2007fd6a59fe58f0b8cca33664dcc162b2d7ee4d1445e`

```dockerfile
```

-	Layers:
	-	`sha256:f206c0512478eb8f1e53a67e1f26aecfe8313c7df5c4105d79167afb8585b1df`  
		Last Modified: Mon, 28 Dec 2026 09:49:25 GMT  
		Size: 4.8 MB (4789481 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:36cab432dd91841f09159129894f3147849a00be1d6563dfa559430d9a27dd47`  
		Last Modified: Mon, 28 Dec 2026 09:49:25 GMT  
		Size: 33.7 KB (33669 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:10-ubi` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:887522186a366ef04d0699b168ca70c394cb66e6e99fe290db1ac37bc55db30e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.3 MB (158315433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ad79f5482b3bdcad74d08f883f5f6aed979bae1c2ec1bd0904518bb93ae36b1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:33:57 GMT
ENV container oci
# Wed, 23 Dec 2026 07:33:58 GMT
COPY dir:17a3f5c7a298dfd30c47529a3157f1486dac5e13e9541a993a50176bf23f028d in /      
# Wed, 23 Dec 2026 07:33:58 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:33:59 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:33:35Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:33:35Z" "architecture"="aarch64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:33:35Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Thu, 31 Dec 2026 16:52:41 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Thu, 31 Dec 2026 16:52:44 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Thu, 31 Dec 2026 16:52:44 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Thu, 31 Dec 2026 16:52:44 GMT
ENV GOSU_VERSION=1.20
# Thu, 31 Dec 2026 16:52:48 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 31 Dec 2026 16:52:48 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Thu, 31 Dec 2026 16:52:48 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Thu, 31 Dec 2026 16:52:48 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=10.11.20 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Thu, 31 Dec 2026 16:52:48 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Thu, 31 Dec 2026 16:52:48 GMT
ARG MARIADB_VERSION=10.11.20
# Thu, 31 Dec 2026 16:52:48 GMT
ENV MARIADB_VERSION=10.11.20
# Thu, 31 Dec 2026 16:53:12 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Thu, 31 Dec 2026 16:53:12 GMT
VOLUME [/var/lib/mysql]
# Thu, 31 Dec 2026 16:53:13 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Thu, 31 Dec 2026 16:53:13 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Thu, 31 Dec 2026 16:53:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 31 Dec 2026 16:53:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 31 Dec 2026 16:53:13 GMT
USER mysql
# Thu, 31 Dec 2026 16:53:13 GMT
EXPOSE map[3306/tcp:{}]
# Thu, 31 Dec 2026 16:53:13 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6acc166261fd1758dd1c6d4a7d340d3f4739d0132f7fec9c8fa464ed0d96c80c`  
		Last Modified: Thu, 31 Dec 2026 16:53:36 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b11a228c038ff437f9416927de53c1e04e825318712c4c73603a8c794741fa32`  
		Last Modified: Thu, 31 Dec 2026 16:53:36 GMT  
		Size: 2.0 MB (1967151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53e23f865b836307f1ebbd2bdc681b5544943cf037acaeadfcf6bb0579725998`  
		Last Modified: Thu, 31 Dec 2026 16:53:36 GMT  
		Size: 7.1 MB (7064921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb6a455bcd438fe3fa4c4620fbfdb60859a2068fee7b5bd7095f2de50c3d7d5f`  
		Last Modified: Thu, 31 Dec 2026 16:53:36 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:691f43882ea0f2e296e82a753fccd372199c1627ce07e6a494d090ee4327536b`  
		Last Modified: Thu, 31 Dec 2026 16:53:37 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6bf76e661e81d490af1886d3e0271f2b83071b5225e96dfd58ea9ba94320a1b`  
		Last Modified: Thu, 31 Dec 2026 16:53:40 GMT  
		Size: 110.5 MB (110491080 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03266b89dca12a7d6b8f968779ef7f6364650796ed26320468d8d92b334a4722`  
		Last Modified: Thu, 31 Dec 2026 16:53:37 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08847aced507757f20f8e5de22637ded047cf12af8a38b2f98e03e81d83c9da6`  
		Last Modified: Thu, 31 Dec 2026 16:53:38 GMT  
		Size: 4.2 KB (4199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:200e0880df0d8bed161ecdd152b850291175bdb6df2f81cedda57ea7d5ffb40e`  
		Last Modified: Thu, 31 Dec 2026 16:53:38 GMT  
		Size: 8.5 KB (8458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:3da533eed6743140174cb1939f196424a12db64b647c095ce632d306693ca9f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4814709 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24003bb528052ee7be2614521eefc970a56571f2853ec170d4833d73eec3c842`

```dockerfile
```

-	Layers:
	-	`sha256:08271579fd07655800602324c30452a14568239444b5034c4288ea81d2e76e03`  
		Last Modified: Thu, 31 Dec 2026 16:53:36 GMT  
		Size: 4.8 MB (4780873 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cbc9d45d734e730f57d65816eec5bc45ce54383995efff971d91e060ad8c689`  
		Last Modified: Thu, 31 Dec 2026 16:53:36 GMT  
		Size: 33.8 KB (33836 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:10-ubi` - linux; ppc64le

```console
$ docker pull mariadb@sha256:9acdd74a84031e4fd50f57a41da8eb11222b66f18035179eb5daf935db7c33e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.9 MB (172912904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb57363394d0c86bed1d7be2ada42da466078b05addd1bb0e1c077193866cb55`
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
# Fri, 18 Dec 2026 23:59:57 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Fri, 18 Dec 2026 23:59:58 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Fri, 18 Dec 2026 23:59:58 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=10.11.20 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Fri, 18 Dec 2026 23:59:58 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Fri, 18 Dec 2026 23:59:58 GMT
ARG MARIADB_VERSION=10.11.20
# Fri, 18 Dec 2026 23:59:58 GMT
ENV MARIADB_VERSION=10.11.20
# Sat, 19 Dec 2026 00:00:42 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Sat, 19 Dec 2026 00:00:42 GMT
VOLUME [/var/lib/mysql]
# Sat, 19 Dec 2026 00:00:42 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 00:00:42 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Sat, 19 Dec 2026 00:00:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 00:00:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 00:00:43 GMT
USER mysql
# Sat, 19 Dec 2026 00:00:43 GMT
EXPOSE map[3306/tcp:{}]
# Sat, 19 Dec 2026 00:00:43 GMT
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
	-	`sha256:b7ba816f0b81068060d2156adf884a347235447b6d0789af25b10699c2c73dc6`  
		Last Modified: Sat, 19 Dec 2026 00:01:30 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6af7ab68df27514a8654dcf2941eb5846244cd7c79bd4234741d002c2b9cbb7b`  
		Last Modified: Sat, 19 Dec 2026 00:01:32 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4e25f3e5cb17bcd85fbafdd4bf991b916d3028c604ce3df50491eb4b0225dce`  
		Last Modified: Sat, 19 Dec 2026 00:01:34 GMT  
		Size: 118.8 MB (118818932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fce33b2ced857075218f7e9d7ef57f32c3f11ceaf1cc26032811f0565416f5b8`  
		Last Modified: Sat, 19 Dec 2026 00:01:32 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bb27b8ea0e030af8204d165f7df8b77e1855afaa7a128051e5d81979ab8c6f4`  
		Last Modified: Sat, 19 Dec 2026 00:01:32 GMT  
		Size: 4.2 KB (4200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c4580f571a970e6383e6ebd757710105d841efc1a30c5b0fd131331327f2dd2`  
		Last Modified: Sat, 19 Dec 2026 00:01:33 GMT  
		Size: 8.5 KB (8456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:cddbf6ccda2c6b408a5d0b5d89a75143067818f25e4db4f51359a5fac5859d2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4810093 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15d92be3bb2221223cb799ac3b38a043a84efdf08e74c7ed0a97735429e36148`

```dockerfile
```

-	Layers:
	-	`sha256:5c0fa960b1e4b81843820bc25dfd4439a14fd8c80fd1cc283e6cf4bf13032159`  
		Last Modified: Sat, 19 Dec 2026 00:01:31 GMT  
		Size: 4.8 MB (4776368 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3f21e78d6782e7da51de1ae10fbc656bda9629421116dd3bff896aa3b56fdf0`  
		Last Modified: Sat, 19 Dec 2026 00:01:30 GMT  
		Size: 33.7 KB (33725 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:10-ubi` - linux; s390x

```console
$ docker pull mariadb@sha256:f791cb09eeb0f4f813e5099edd8c57a672f6d07880803947328295792c01b000
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.9 MB (159850505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9cae4ffed766a5812e572998d35c9c37a7ad87d4d069ce26860edf58f8488dd`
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
# Sat, 19 Dec 2026 05:22:32 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Sat, 19 Dec 2026 05:22:32 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Sat, 19 Dec 2026 05:22:32 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=10.11.20 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Sat, 19 Dec 2026 05:22:32 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Sat, 19 Dec 2026 05:22:32 GMT
ARG MARIADB_VERSION=10.11.20
# Sat, 19 Dec 2026 05:22:32 GMT
ENV MARIADB_VERSION=10.11.20
# Sat, 19 Dec 2026 05:22:52 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Sat, 19 Dec 2026 05:22:52 GMT
VOLUME [/var/lib/mysql]
# Sat, 19 Dec 2026 05:22:52 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 05:22:52 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Sat, 19 Dec 2026 05:22:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 05:22:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 05:22:52 GMT
USER mysql
# Sat, 19 Dec 2026 05:22:52 GMT
EXPOSE map[3306/tcp:{}]
# Sat, 19 Dec 2026 05:22:52 GMT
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
	-	`sha256:ef8b8d19c8149ec1a19ea7557cd60c50f04a57e62b93e8d7f22f9ecbeec3195f`  
		Last Modified: Sat, 19 Dec 2026 05:23:23 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c328ae620cbc37bbc1483f2d2cd2fc83bdc36fd7a8a96961ec14f9b94a2842fd`  
		Last Modified: Sat, 19 Dec 2026 05:23:23 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62b95f49e1073303e6c81802b1302c7d366f669c94a18338a4cc74fbda2ae4a8`  
		Last Modified: Sat, 19 Dec 2026 05:23:25 GMT  
		Size: 112.1 MB (112060858 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3466ff8d80a45cc7d658bc39d7b1ad7b0a8abd7419a64f09ef5aad5e673d263`  
		Last Modified: Sat, 19 Dec 2026 05:23:23 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f371f1cfc33358ebd6dabd729339279e223d77a4e86528ff05d76243e8a4908`  
		Last Modified: Sat, 19 Dec 2026 05:23:24 GMT  
		Size: 4.2 KB (4198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:732af411c3b9becc30d52af04c437a4403d8ce04130be8c06bbf4937985d30f7`  
		Last Modified: Sat, 19 Dec 2026 05:23:24 GMT  
		Size: 8.5 KB (8456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:36f3f7373bcb3cd181d25be6a3ea9fd318490f4b60baef551a2b284540f520f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4804455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b2bfa6cb7023dd5ad4c9a5eea727282b33d23b945bc2e0305777db39413a8f3`

```dockerfile
```

-	Layers:
	-	`sha256:f5e47b265cb852c6a5b61e9024bdcd7832cf79b88c9927e70b37bd744471dc66`  
		Last Modified: Sat, 19 Dec 2026 05:23:23 GMT  
		Size: 4.8 MB (4770786 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:31a86b8db15d5d70e1251b626581b5bfa3ed4b52979ff849219a637fd897b7d1`  
		Last Modified: Sat, 19 Dec 2026 05:23:23 GMT  
		Size: 33.7 KB (33669 bytes)  
		MIME: application/vnd.in-toto+json
