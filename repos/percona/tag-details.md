<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `percona`

-	[`percona:8`](#percona8)
-	[`percona:8-centos`](#percona8-centos)
-	[`percona:8.0`](#percona80)
-	[`percona:8.0-centos`](#percona80-centos)
-	[`percona:8.0.46-37`](#percona8046-37)
-	[`percona:8.0.46-37-centos`](#percona8046-37-centos)
-	[`percona:9`](#percona9)
-	[`percona:9.7`](#percona97)
-	[`percona:9.7.4-4`](#percona974-4)
-	[`percona:ps-8`](#perconaps-8)
-	[`percona:ps-8.0`](#perconaps-80)
-	[`percona:ps-8.0.46-37`](#perconaps-8046-37)
-	[`percona:ps-9`](#perconaps-9)
-	[`percona:ps-9.7`](#perconaps-97)
-	[`percona:ps-9.7.4-4`](#perconaps-974-4)
-	[`percona:psmdb-6.0`](#perconapsmdb-60)
-	[`percona:psmdb-6.0.29`](#perconapsmdb-6029)
-	[`percona:psmdb-7.0`](#perconapsmdb-70)
-	[`percona:psmdb-7.0.45`](#perconapsmdb-7045)
-	[`percona:psmdb-8.0`](#perconapsmdb-80)
-	[`percona:psmdb-8.0.34`](#perconapsmdb-8034)
-	[`percona:psmdb-8.3`](#perconapsmdb-83)
-	[`percona:psmdb-8.3.13`](#perconapsmdb-8313)

## `percona:8`

```console
$ docker pull percona@sha256:794f23106ee94587f13f042df003a93274b4737df41260b60007f3d017aac617
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:8` - linux; amd64

```console
$ docker pull percona@sha256:c253a5c15836b8c52332900cbfb9905e81bea4940793c91af744d3d95b9cb42d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.9 MB (411865324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bfecceede25a60c0f7e5ca641c1e52c80af44ad580b938df0e60c7d7df43e9e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:28:25 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:28:25 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_VERSION=8.0.46-37.1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV MYSQL_SHELL_VERSION=8.0.46-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_PERCONA_VERSION=8.0.46-37.1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_MYSQL_SHELL_VERSION=8.0.46-1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_TELEMETRY_VERSION=8.0.46-37-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:28:25 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:28:25 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:35 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-80 ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:29:12 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:12 GMT
USER mysql
# Fri, 11 Dec 2026 00:29:12 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:29:12 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd44fdd54eafd915a035b68d9b05221cc7406ebe232778c8192241806a8e62c`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.4 KB (1375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29c8959b004ccd96bb83b4125c5d9c497de5a6b6bd09281da689118f890f5879`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 9.7 MB (9651181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99acb96881ab3c5ed0f9f7c175679e6179e1d0b1593f6d645772ce44cfab2ca4`  
		Last Modified: Fri, 11 Dec 2026 00:30:02 GMT  
		Size: 361.6 MB (361570976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06320c40edaaa7644b5f44f5759391a1ee4d013a85d0f6b9eab0059a2ad2fa13`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.1 KB (1122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ce605bb84c9a18289913224f2799a581dafd6cf24c465a3afe726c5119724`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99701e4deaa77022ac301804cc2bc300ac62ac9f92c948678b63d3a1a6f4f030`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:8` - unknown; unknown

```console
$ docker pull percona@sha256:0bc59ed178d868b09ae80a4fd05a15906ef14118fac3ab0801320c173d7649a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 KB (30847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e8ecc8c59a14b595e62be2c0ada3bf8a4c678be37768751509d095f6a717f09`

```dockerfile
```

-	Layers:
	-	`sha256:fc099db8fe26608df05cd463abbe5adde2df7f6e05e07f60e350ba695f5fd247`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 30.8 KB (30847 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:8-centos`

```console
$ docker pull percona@sha256:794f23106ee94587f13f042df003a93274b4737df41260b60007f3d017aac617
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:8-centos` - linux; amd64

```console
$ docker pull percona@sha256:c253a5c15836b8c52332900cbfb9905e81bea4940793c91af744d3d95b9cb42d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.9 MB (411865324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bfecceede25a60c0f7e5ca641c1e52c80af44ad580b938df0e60c7d7df43e9e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:28:25 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:28:25 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_VERSION=8.0.46-37.1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV MYSQL_SHELL_VERSION=8.0.46-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_PERCONA_VERSION=8.0.46-37.1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_MYSQL_SHELL_VERSION=8.0.46-1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_TELEMETRY_VERSION=8.0.46-37-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:28:25 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:28:25 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:35 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-80 ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:29:12 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:12 GMT
USER mysql
# Fri, 11 Dec 2026 00:29:12 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:29:12 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd44fdd54eafd915a035b68d9b05221cc7406ebe232778c8192241806a8e62c`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.4 KB (1375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29c8959b004ccd96bb83b4125c5d9c497de5a6b6bd09281da689118f890f5879`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 9.7 MB (9651181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99acb96881ab3c5ed0f9f7c175679e6179e1d0b1593f6d645772ce44cfab2ca4`  
		Last Modified: Fri, 11 Dec 2026 00:30:02 GMT  
		Size: 361.6 MB (361570976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06320c40edaaa7644b5f44f5759391a1ee4d013a85d0f6b9eab0059a2ad2fa13`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.1 KB (1122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ce605bb84c9a18289913224f2799a581dafd6cf24c465a3afe726c5119724`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99701e4deaa77022ac301804cc2bc300ac62ac9f92c948678b63d3a1a6f4f030`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:8-centos` - unknown; unknown

```console
$ docker pull percona@sha256:0bc59ed178d868b09ae80a4fd05a15906ef14118fac3ab0801320c173d7649a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 KB (30847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e8ecc8c59a14b595e62be2c0ada3bf8a4c678be37768751509d095f6a717f09`

```dockerfile
```

-	Layers:
	-	`sha256:fc099db8fe26608df05cd463abbe5adde2df7f6e05e07f60e350ba695f5fd247`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 30.8 KB (30847 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:8.0`

```console
$ docker pull percona@sha256:794f23106ee94587f13f042df003a93274b4737df41260b60007f3d017aac617
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:8.0` - linux; amd64

```console
$ docker pull percona@sha256:c253a5c15836b8c52332900cbfb9905e81bea4940793c91af744d3d95b9cb42d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.9 MB (411865324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bfecceede25a60c0f7e5ca641c1e52c80af44ad580b938df0e60c7d7df43e9e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:28:25 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:28:25 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_VERSION=8.0.46-37.1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV MYSQL_SHELL_VERSION=8.0.46-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_PERCONA_VERSION=8.0.46-37.1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_MYSQL_SHELL_VERSION=8.0.46-1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_TELEMETRY_VERSION=8.0.46-37-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:28:25 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:28:25 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:35 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-80 ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:29:12 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:12 GMT
USER mysql
# Fri, 11 Dec 2026 00:29:12 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:29:12 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd44fdd54eafd915a035b68d9b05221cc7406ebe232778c8192241806a8e62c`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.4 KB (1375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29c8959b004ccd96bb83b4125c5d9c497de5a6b6bd09281da689118f890f5879`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 9.7 MB (9651181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99acb96881ab3c5ed0f9f7c175679e6179e1d0b1593f6d645772ce44cfab2ca4`  
		Last Modified: Fri, 11 Dec 2026 00:30:02 GMT  
		Size: 361.6 MB (361570976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06320c40edaaa7644b5f44f5759391a1ee4d013a85d0f6b9eab0059a2ad2fa13`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.1 KB (1122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ce605bb84c9a18289913224f2799a581dafd6cf24c465a3afe726c5119724`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99701e4deaa77022ac301804cc2bc300ac62ac9f92c948678b63d3a1a6f4f030`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:8.0` - unknown; unknown

```console
$ docker pull percona@sha256:0bc59ed178d868b09ae80a4fd05a15906ef14118fac3ab0801320c173d7649a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 KB (30847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e8ecc8c59a14b595e62be2c0ada3bf8a4c678be37768751509d095f6a717f09`

```dockerfile
```

-	Layers:
	-	`sha256:fc099db8fe26608df05cd463abbe5adde2df7f6e05e07f60e350ba695f5fd247`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 30.8 KB (30847 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:8.0-centos`

```console
$ docker pull percona@sha256:794f23106ee94587f13f042df003a93274b4737df41260b60007f3d017aac617
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:8.0-centos` - linux; amd64

```console
$ docker pull percona@sha256:c253a5c15836b8c52332900cbfb9905e81bea4940793c91af744d3d95b9cb42d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.9 MB (411865324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bfecceede25a60c0f7e5ca641c1e52c80af44ad580b938df0e60c7d7df43e9e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:28:25 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:28:25 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_VERSION=8.0.46-37.1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV MYSQL_SHELL_VERSION=8.0.46-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_PERCONA_VERSION=8.0.46-37.1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_MYSQL_SHELL_VERSION=8.0.46-1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_TELEMETRY_VERSION=8.0.46-37-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:28:25 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:28:25 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:35 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-80 ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:29:12 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:12 GMT
USER mysql
# Fri, 11 Dec 2026 00:29:12 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:29:12 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd44fdd54eafd915a035b68d9b05221cc7406ebe232778c8192241806a8e62c`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.4 KB (1375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29c8959b004ccd96bb83b4125c5d9c497de5a6b6bd09281da689118f890f5879`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 9.7 MB (9651181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99acb96881ab3c5ed0f9f7c175679e6179e1d0b1593f6d645772ce44cfab2ca4`  
		Last Modified: Fri, 11 Dec 2026 00:30:02 GMT  
		Size: 361.6 MB (361570976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06320c40edaaa7644b5f44f5759391a1ee4d013a85d0f6b9eab0059a2ad2fa13`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.1 KB (1122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ce605bb84c9a18289913224f2799a581dafd6cf24c465a3afe726c5119724`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99701e4deaa77022ac301804cc2bc300ac62ac9f92c948678b63d3a1a6f4f030`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:8.0-centos` - unknown; unknown

```console
$ docker pull percona@sha256:0bc59ed178d868b09ae80a4fd05a15906ef14118fac3ab0801320c173d7649a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 KB (30847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e8ecc8c59a14b595e62be2c0ada3bf8a4c678be37768751509d095f6a717f09`

```dockerfile
```

-	Layers:
	-	`sha256:fc099db8fe26608df05cd463abbe5adde2df7f6e05e07f60e350ba695f5fd247`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 30.8 KB (30847 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:8.0.46-37`

```console
$ docker pull percona@sha256:794f23106ee94587f13f042df003a93274b4737df41260b60007f3d017aac617
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:8.0.46-37` - linux; amd64

```console
$ docker pull percona@sha256:c253a5c15836b8c52332900cbfb9905e81bea4940793c91af744d3d95b9cb42d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.9 MB (411865324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bfecceede25a60c0f7e5ca641c1e52c80af44ad580b938df0e60c7d7df43e9e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:28:25 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:28:25 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_VERSION=8.0.46-37.1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV MYSQL_SHELL_VERSION=8.0.46-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_PERCONA_VERSION=8.0.46-37.1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_MYSQL_SHELL_VERSION=8.0.46-1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_TELEMETRY_VERSION=8.0.46-37-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:28:25 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:28:25 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:35 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-80 ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:29:12 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:12 GMT
USER mysql
# Fri, 11 Dec 2026 00:29:12 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:29:12 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd44fdd54eafd915a035b68d9b05221cc7406ebe232778c8192241806a8e62c`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.4 KB (1375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29c8959b004ccd96bb83b4125c5d9c497de5a6b6bd09281da689118f890f5879`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 9.7 MB (9651181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99acb96881ab3c5ed0f9f7c175679e6179e1d0b1593f6d645772ce44cfab2ca4`  
		Last Modified: Fri, 11 Dec 2026 00:30:02 GMT  
		Size: 361.6 MB (361570976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06320c40edaaa7644b5f44f5759391a1ee4d013a85d0f6b9eab0059a2ad2fa13`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.1 KB (1122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ce605bb84c9a18289913224f2799a581dafd6cf24c465a3afe726c5119724`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99701e4deaa77022ac301804cc2bc300ac62ac9f92c948678b63d3a1a6f4f030`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:8.0.46-37` - unknown; unknown

```console
$ docker pull percona@sha256:0bc59ed178d868b09ae80a4fd05a15906ef14118fac3ab0801320c173d7649a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 KB (30847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e8ecc8c59a14b595e62be2c0ada3bf8a4c678be37768751509d095f6a717f09`

```dockerfile
```

-	Layers:
	-	`sha256:fc099db8fe26608df05cd463abbe5adde2df7f6e05e07f60e350ba695f5fd247`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 30.8 KB (30847 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:8.0.46-37-centos`

```console
$ docker pull percona@sha256:794f23106ee94587f13f042df003a93274b4737df41260b60007f3d017aac617
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:8.0.46-37-centos` - linux; amd64

```console
$ docker pull percona@sha256:c253a5c15836b8c52332900cbfb9905e81bea4940793c91af744d3d95b9cb42d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.9 MB (411865324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bfecceede25a60c0f7e5ca641c1e52c80af44ad580b938df0e60c7d7df43e9e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:28:25 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:28:25 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_VERSION=8.0.46-37.1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV MYSQL_SHELL_VERSION=8.0.46-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_PERCONA_VERSION=8.0.46-37.1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_MYSQL_SHELL_VERSION=8.0.46-1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_TELEMETRY_VERSION=8.0.46-37-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:28:25 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:28:25 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:35 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-80 ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:29:12 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:12 GMT
USER mysql
# Fri, 11 Dec 2026 00:29:12 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:29:12 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd44fdd54eafd915a035b68d9b05221cc7406ebe232778c8192241806a8e62c`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.4 KB (1375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29c8959b004ccd96bb83b4125c5d9c497de5a6b6bd09281da689118f890f5879`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 9.7 MB (9651181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99acb96881ab3c5ed0f9f7c175679e6179e1d0b1593f6d645772ce44cfab2ca4`  
		Last Modified: Fri, 11 Dec 2026 00:30:02 GMT  
		Size: 361.6 MB (361570976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06320c40edaaa7644b5f44f5759391a1ee4d013a85d0f6b9eab0059a2ad2fa13`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.1 KB (1122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ce605bb84c9a18289913224f2799a581dafd6cf24c465a3afe726c5119724`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99701e4deaa77022ac301804cc2bc300ac62ac9f92c948678b63d3a1a6f4f030`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:8.0.46-37-centos` - unknown; unknown

```console
$ docker pull percona@sha256:0bc59ed178d868b09ae80a4fd05a15906ef14118fac3ab0801320c173d7649a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 KB (30847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e8ecc8c59a14b595e62be2c0ada3bf8a4c678be37768751509d095f6a717f09`

```dockerfile
```

-	Layers:
	-	`sha256:fc099db8fe26608df05cd463abbe5adde2df7f6e05e07f60e350ba695f5fd247`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 30.8 KB (30847 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:9`

```console
$ docker pull percona@sha256:60f20f574ed1a4d6b416f3f3c95255d07ad5471809ded9db2bf894b611608daf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:9` - linux; amd64

```console
$ docker pull percona@sha256:28e3986165edba27d42c237f9b1529e2d3141e8ed44d53baf2a19239ef56533a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.9 MB (458855100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ad3ead965616fe4c6c2e47017f57f7b76c0fb7834e6b0e4fdbe9a40d104ef6e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:27:58 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:27:58 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_VERSION=9.7.4-4.1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_PERCONA_VERSION=9.7.4-4.1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_TELEMETRY_VERSION=9.7.4-4-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:27:58 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:27:58 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:08 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-97-lts ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         curl-minimal         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:28:47 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:28:47 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:28:47 GMT
USER mysql
# Fri, 11 Dec 2026 00:28:47 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:28:47 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5493e974c9a4e574f95102c9bba437c7bf88ac16b744e8a985d7e371f9e58975`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.4 KB (1374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:782ecbf348983715c7f33168293b879e3a6d2d8b96d1d4adcf4b685bbf54f7df`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 9.7 MB (9651162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b96e7e6fda743d5f7965b21cd935f21266705317d6c6d7bd0274bf13e3c5777`  
		Last Modified: Fri, 11 Dec 2026 00:29:38 GMT  
		Size: 408.6 MB (408560774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a84fecf443940d41c03be47870d1bc8fcba7d153b449f9002d2c2dd35906be25`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.1 KB (1119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7679bd5c023ae7e1cfc8d92f0dc34cd9795f6a214710ac7197c34db26568490c`  
		Last Modified: Fri, 11 Dec 2026 00:29:31 GMT  
		Size: 4.0 KB (3959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4035efd36c6e920bd26f181642ef28967d3b406bf1b7fbb9ff77a27bcf7a75f`  
		Last Modified: Fri, 11 Dec 2026 00:29:32 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:9` - unknown; unknown

```console
$ docker pull percona@sha256:75950c59d2a96c374cc92cf7eeea25d0298590c4843864c3596194e74a7c9a75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.0 KB (30006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3457203ffd1a5a6426ef61ea219bef3b2563845d4fb9d47e5044e81ea9891015`

```dockerfile
```

-	Layers:
	-	`sha256:bf31400b458bac2ef9dff500b4a568c8ce2d2ba659c4237f26d43930f48f31fb`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 30.0 KB (30006 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:9.7`

```console
$ docker pull percona@sha256:60f20f574ed1a4d6b416f3f3c95255d07ad5471809ded9db2bf894b611608daf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:9.7` - linux; amd64

```console
$ docker pull percona@sha256:28e3986165edba27d42c237f9b1529e2d3141e8ed44d53baf2a19239ef56533a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.9 MB (458855100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ad3ead965616fe4c6c2e47017f57f7b76c0fb7834e6b0e4fdbe9a40d104ef6e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:27:58 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:27:58 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_VERSION=9.7.4-4.1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_PERCONA_VERSION=9.7.4-4.1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_TELEMETRY_VERSION=9.7.4-4-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:27:58 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:27:58 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:08 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-97-lts ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         curl-minimal         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:28:47 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:28:47 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:28:47 GMT
USER mysql
# Fri, 11 Dec 2026 00:28:47 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:28:47 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5493e974c9a4e574f95102c9bba437c7bf88ac16b744e8a985d7e371f9e58975`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.4 KB (1374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:782ecbf348983715c7f33168293b879e3a6d2d8b96d1d4adcf4b685bbf54f7df`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 9.7 MB (9651162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b96e7e6fda743d5f7965b21cd935f21266705317d6c6d7bd0274bf13e3c5777`  
		Last Modified: Fri, 11 Dec 2026 00:29:38 GMT  
		Size: 408.6 MB (408560774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a84fecf443940d41c03be47870d1bc8fcba7d153b449f9002d2c2dd35906be25`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.1 KB (1119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7679bd5c023ae7e1cfc8d92f0dc34cd9795f6a214710ac7197c34db26568490c`  
		Last Modified: Fri, 11 Dec 2026 00:29:31 GMT  
		Size: 4.0 KB (3959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4035efd36c6e920bd26f181642ef28967d3b406bf1b7fbb9ff77a27bcf7a75f`  
		Last Modified: Fri, 11 Dec 2026 00:29:32 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:9.7` - unknown; unknown

```console
$ docker pull percona@sha256:75950c59d2a96c374cc92cf7eeea25d0298590c4843864c3596194e74a7c9a75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.0 KB (30006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3457203ffd1a5a6426ef61ea219bef3b2563845d4fb9d47e5044e81ea9891015`

```dockerfile
```

-	Layers:
	-	`sha256:bf31400b458bac2ef9dff500b4a568c8ce2d2ba659c4237f26d43930f48f31fb`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 30.0 KB (30006 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:9.7.4-4`

```console
$ docker pull percona@sha256:60f20f574ed1a4d6b416f3f3c95255d07ad5471809ded9db2bf894b611608daf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:9.7.4-4` - linux; amd64

```console
$ docker pull percona@sha256:28e3986165edba27d42c237f9b1529e2d3141e8ed44d53baf2a19239ef56533a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.9 MB (458855100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ad3ead965616fe4c6c2e47017f57f7b76c0fb7834e6b0e4fdbe9a40d104ef6e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:27:58 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:27:58 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_VERSION=9.7.4-4.1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_PERCONA_VERSION=9.7.4-4.1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_TELEMETRY_VERSION=9.7.4-4-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:27:58 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:27:58 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:08 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-97-lts ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         curl-minimal         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:28:47 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:28:47 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:28:47 GMT
USER mysql
# Fri, 11 Dec 2026 00:28:47 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:28:47 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5493e974c9a4e574f95102c9bba437c7bf88ac16b744e8a985d7e371f9e58975`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.4 KB (1374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:782ecbf348983715c7f33168293b879e3a6d2d8b96d1d4adcf4b685bbf54f7df`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 9.7 MB (9651162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b96e7e6fda743d5f7965b21cd935f21266705317d6c6d7bd0274bf13e3c5777`  
		Last Modified: Fri, 11 Dec 2026 00:29:38 GMT  
		Size: 408.6 MB (408560774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a84fecf443940d41c03be47870d1bc8fcba7d153b449f9002d2c2dd35906be25`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.1 KB (1119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7679bd5c023ae7e1cfc8d92f0dc34cd9795f6a214710ac7197c34db26568490c`  
		Last Modified: Fri, 11 Dec 2026 00:29:31 GMT  
		Size: 4.0 KB (3959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4035efd36c6e920bd26f181642ef28967d3b406bf1b7fbb9ff77a27bcf7a75f`  
		Last Modified: Fri, 11 Dec 2026 00:29:32 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:9.7.4-4` - unknown; unknown

```console
$ docker pull percona@sha256:75950c59d2a96c374cc92cf7eeea25d0298590c4843864c3596194e74a7c9a75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.0 KB (30006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3457203ffd1a5a6426ef61ea219bef3b2563845d4fb9d47e5044e81ea9891015`

```dockerfile
```

-	Layers:
	-	`sha256:bf31400b458bac2ef9dff500b4a568c8ce2d2ba659c4237f26d43930f48f31fb`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 30.0 KB (30006 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:ps-8`

```console
$ docker pull percona@sha256:794f23106ee94587f13f042df003a93274b4737df41260b60007f3d017aac617
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:ps-8` - linux; amd64

```console
$ docker pull percona@sha256:c253a5c15836b8c52332900cbfb9905e81bea4940793c91af744d3d95b9cb42d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.9 MB (411865324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bfecceede25a60c0f7e5ca641c1e52c80af44ad580b938df0e60c7d7df43e9e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:28:25 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:28:25 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_VERSION=8.0.46-37.1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV MYSQL_SHELL_VERSION=8.0.46-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_PERCONA_VERSION=8.0.46-37.1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_MYSQL_SHELL_VERSION=8.0.46-1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_TELEMETRY_VERSION=8.0.46-37-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:28:25 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:28:25 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:35 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-80 ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:29:12 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:12 GMT
USER mysql
# Fri, 11 Dec 2026 00:29:12 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:29:12 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd44fdd54eafd915a035b68d9b05221cc7406ebe232778c8192241806a8e62c`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.4 KB (1375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29c8959b004ccd96bb83b4125c5d9c497de5a6b6bd09281da689118f890f5879`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 9.7 MB (9651181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99acb96881ab3c5ed0f9f7c175679e6179e1d0b1593f6d645772ce44cfab2ca4`  
		Last Modified: Fri, 11 Dec 2026 00:30:02 GMT  
		Size: 361.6 MB (361570976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06320c40edaaa7644b5f44f5759391a1ee4d013a85d0f6b9eab0059a2ad2fa13`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.1 KB (1122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ce605bb84c9a18289913224f2799a581dafd6cf24c465a3afe726c5119724`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99701e4deaa77022ac301804cc2bc300ac62ac9f92c948678b63d3a1a6f4f030`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:ps-8` - unknown; unknown

```console
$ docker pull percona@sha256:0bc59ed178d868b09ae80a4fd05a15906ef14118fac3ab0801320c173d7649a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 KB (30847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e8ecc8c59a14b595e62be2c0ada3bf8a4c678be37768751509d095f6a717f09`

```dockerfile
```

-	Layers:
	-	`sha256:fc099db8fe26608df05cd463abbe5adde2df7f6e05e07f60e350ba695f5fd247`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 30.8 KB (30847 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:ps-8.0`

```console
$ docker pull percona@sha256:794f23106ee94587f13f042df003a93274b4737df41260b60007f3d017aac617
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:ps-8.0` - linux; amd64

```console
$ docker pull percona@sha256:c253a5c15836b8c52332900cbfb9905e81bea4940793c91af744d3d95b9cb42d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.9 MB (411865324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bfecceede25a60c0f7e5ca641c1e52c80af44ad580b938df0e60c7d7df43e9e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:28:25 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:28:25 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_VERSION=8.0.46-37.1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV MYSQL_SHELL_VERSION=8.0.46-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_PERCONA_VERSION=8.0.46-37.1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_MYSQL_SHELL_VERSION=8.0.46-1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_TELEMETRY_VERSION=8.0.46-37-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:28:25 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:28:25 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:35 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-80 ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:29:12 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:12 GMT
USER mysql
# Fri, 11 Dec 2026 00:29:12 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:29:12 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd44fdd54eafd915a035b68d9b05221cc7406ebe232778c8192241806a8e62c`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.4 KB (1375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29c8959b004ccd96bb83b4125c5d9c497de5a6b6bd09281da689118f890f5879`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 9.7 MB (9651181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99acb96881ab3c5ed0f9f7c175679e6179e1d0b1593f6d645772ce44cfab2ca4`  
		Last Modified: Fri, 11 Dec 2026 00:30:02 GMT  
		Size: 361.6 MB (361570976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06320c40edaaa7644b5f44f5759391a1ee4d013a85d0f6b9eab0059a2ad2fa13`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.1 KB (1122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ce605bb84c9a18289913224f2799a581dafd6cf24c465a3afe726c5119724`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99701e4deaa77022ac301804cc2bc300ac62ac9f92c948678b63d3a1a6f4f030`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:ps-8.0` - unknown; unknown

```console
$ docker pull percona@sha256:0bc59ed178d868b09ae80a4fd05a15906ef14118fac3ab0801320c173d7649a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 KB (30847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e8ecc8c59a14b595e62be2c0ada3bf8a4c678be37768751509d095f6a717f09`

```dockerfile
```

-	Layers:
	-	`sha256:fc099db8fe26608df05cd463abbe5adde2df7f6e05e07f60e350ba695f5fd247`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 30.8 KB (30847 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:ps-8.0.46-37`

```console
$ docker pull percona@sha256:794f23106ee94587f13f042df003a93274b4737df41260b60007f3d017aac617
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:ps-8.0.46-37` - linux; amd64

```console
$ docker pull percona@sha256:c253a5c15836b8c52332900cbfb9905e81bea4940793c91af744d3d95b9cb42d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.9 MB (411865324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bfecceede25a60c0f7e5ca641c1e52c80af44ad580b938df0e60c7d7df43e9e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:28:25 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:28:25 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_VERSION=8.0.46-37.1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV MYSQL_SHELL_VERSION=8.0.46-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_PERCONA_VERSION=8.0.46-37.1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV FULL_MYSQL_SHELL_VERSION=8.0.46-1.el9
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:28:25 GMT
ENV PS_TELEMETRY_VERSION=8.0.46-37-1
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:28:25 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:28:25 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:28:25 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:35 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-80 ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:29:12 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:29:12 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:12 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:12 GMT
USER mysql
# Fri, 11 Dec 2026 00:29:12 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:29:12 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd44fdd54eafd915a035b68d9b05221cc7406ebe232778c8192241806a8e62c`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.4 KB (1375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29c8959b004ccd96bb83b4125c5d9c497de5a6b6bd09281da689118f890f5879`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 9.7 MB (9651181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99acb96881ab3c5ed0f9f7c175679e6179e1d0b1593f6d645772ce44cfab2ca4`  
		Last Modified: Fri, 11 Dec 2026 00:30:02 GMT  
		Size: 361.6 MB (361570976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06320c40edaaa7644b5f44f5759391a1ee4d013a85d0f6b9eab0059a2ad2fa13`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 1.1 KB (1122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ce605bb84c9a18289913224f2799a581dafd6cf24c465a3afe726c5119724`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99701e4deaa77022ac301804cc2bc300ac62ac9f92c948678b63d3a1a6f4f030`  
		Last Modified: Fri, 11 Dec 2026 00:29:56 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:ps-8.0.46-37` - unknown; unknown

```console
$ docker pull percona@sha256:0bc59ed178d868b09ae80a4fd05a15906ef14118fac3ab0801320c173d7649a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 KB (30847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e8ecc8c59a14b595e62be2c0ada3bf8a4c678be37768751509d095f6a717f09`

```dockerfile
```

-	Layers:
	-	`sha256:fc099db8fe26608df05cd463abbe5adde2df7f6e05e07f60e350ba695f5fd247`  
		Last Modified: Fri, 11 Dec 2026 00:29:55 GMT  
		Size: 30.8 KB (30847 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:ps-9`

```console
$ docker pull percona@sha256:60f20f574ed1a4d6b416f3f3c95255d07ad5471809ded9db2bf894b611608daf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:ps-9` - linux; amd64

```console
$ docker pull percona@sha256:28e3986165edba27d42c237f9b1529e2d3141e8ed44d53baf2a19239ef56533a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.9 MB (458855100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ad3ead965616fe4c6c2e47017f57f7b76c0fb7834e6b0e4fdbe9a40d104ef6e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:27:58 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:27:58 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_VERSION=9.7.4-4.1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_PERCONA_VERSION=9.7.4-4.1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_TELEMETRY_VERSION=9.7.4-4-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:27:58 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:27:58 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:08 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-97-lts ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         curl-minimal         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:28:47 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:28:47 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:28:47 GMT
USER mysql
# Fri, 11 Dec 2026 00:28:47 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:28:47 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5493e974c9a4e574f95102c9bba437c7bf88ac16b744e8a985d7e371f9e58975`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.4 KB (1374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:782ecbf348983715c7f33168293b879e3a6d2d8b96d1d4adcf4b685bbf54f7df`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 9.7 MB (9651162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b96e7e6fda743d5f7965b21cd935f21266705317d6c6d7bd0274bf13e3c5777`  
		Last Modified: Fri, 11 Dec 2026 00:29:38 GMT  
		Size: 408.6 MB (408560774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a84fecf443940d41c03be47870d1bc8fcba7d153b449f9002d2c2dd35906be25`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.1 KB (1119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7679bd5c023ae7e1cfc8d92f0dc34cd9795f6a214710ac7197c34db26568490c`  
		Last Modified: Fri, 11 Dec 2026 00:29:31 GMT  
		Size: 4.0 KB (3959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4035efd36c6e920bd26f181642ef28967d3b406bf1b7fbb9ff77a27bcf7a75f`  
		Last Modified: Fri, 11 Dec 2026 00:29:32 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:ps-9` - unknown; unknown

```console
$ docker pull percona@sha256:75950c59d2a96c374cc92cf7eeea25d0298590c4843864c3596194e74a7c9a75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.0 KB (30006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3457203ffd1a5a6426ef61ea219bef3b2563845d4fb9d47e5044e81ea9891015`

```dockerfile
```

-	Layers:
	-	`sha256:bf31400b458bac2ef9dff500b4a568c8ce2d2ba659c4237f26d43930f48f31fb`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 30.0 KB (30006 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:ps-9.7`

```console
$ docker pull percona@sha256:60f20f574ed1a4d6b416f3f3c95255d07ad5471809ded9db2bf894b611608daf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:ps-9.7` - linux; amd64

```console
$ docker pull percona@sha256:28e3986165edba27d42c237f9b1529e2d3141e8ed44d53baf2a19239ef56533a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.9 MB (458855100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ad3ead965616fe4c6c2e47017f57f7b76c0fb7834e6b0e4fdbe9a40d104ef6e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:27:58 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:27:58 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_VERSION=9.7.4-4.1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_PERCONA_VERSION=9.7.4-4.1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_TELEMETRY_VERSION=9.7.4-4-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:27:58 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:27:58 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:08 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-97-lts ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         curl-minimal         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:28:47 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:28:47 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:28:47 GMT
USER mysql
# Fri, 11 Dec 2026 00:28:47 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:28:47 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5493e974c9a4e574f95102c9bba437c7bf88ac16b744e8a985d7e371f9e58975`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.4 KB (1374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:782ecbf348983715c7f33168293b879e3a6d2d8b96d1d4adcf4b685bbf54f7df`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 9.7 MB (9651162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b96e7e6fda743d5f7965b21cd935f21266705317d6c6d7bd0274bf13e3c5777`  
		Last Modified: Fri, 11 Dec 2026 00:29:38 GMT  
		Size: 408.6 MB (408560774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a84fecf443940d41c03be47870d1bc8fcba7d153b449f9002d2c2dd35906be25`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.1 KB (1119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7679bd5c023ae7e1cfc8d92f0dc34cd9795f6a214710ac7197c34db26568490c`  
		Last Modified: Fri, 11 Dec 2026 00:29:31 GMT  
		Size: 4.0 KB (3959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4035efd36c6e920bd26f181642ef28967d3b406bf1b7fbb9ff77a27bcf7a75f`  
		Last Modified: Fri, 11 Dec 2026 00:29:32 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:ps-9.7` - unknown; unknown

```console
$ docker pull percona@sha256:75950c59d2a96c374cc92cf7eeea25d0298590c4843864c3596194e74a7c9a75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.0 KB (30006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3457203ffd1a5a6426ef61ea219bef3b2563845d4fb9d47e5044e81ea9891015`

```dockerfile
```

-	Layers:
	-	`sha256:bf31400b458bac2ef9dff500b4a568c8ce2d2ba659c4237f26d43930f48f31fb`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 30.0 KB (30006 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:ps-9.7.4-4`

```console
$ docker pull percona@sha256:60f20f574ed1a4d6b416f3f3c95255d07ad5471809ded9db2bf894b611608daf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:ps-9.7.4-4` - linux; amd64

```console
$ docker pull percona@sha256:28e3986165edba27d42c237f9b1529e2d3141e8ed44d53baf2a19239ef56533a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.9 MB (458855100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ad3ead965616fe4c6c2e47017f57f7b76c0fb7834e6b0e4fdbe9a40d104ef6e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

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
# Fri, 11 Dec 2026 00:27:58 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:27:58 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_VERSION=9.7.4-4.1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_PERCONA_VERSION=9.7.4-4.1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV FULL_MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_REPO=testing
# Fri, 11 Dec 2026 00:27:58 GMT
ENV PS_TELEMETRY_VERSION=9.7.4-4-1
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:27:58 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Fri, 11 Dec 2026 00:27:58 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:27:58 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:08 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-97-lts ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         curl-minimal         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Fri, 11 Dec 2026 00:28:46 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Fri, 11 Dec 2026 00:28:47 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:28:47 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:47 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:28:47 GMT
USER mysql
# Fri, 11 Dec 2026 00:28:47 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Fri, 11 Dec 2026 00:28:47 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5493e974c9a4e574f95102c9bba437c7bf88ac16b744e8a985d7e371f9e58975`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.4 KB (1374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:782ecbf348983715c7f33168293b879e3a6d2d8b96d1d4adcf4b685bbf54f7df`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 9.7 MB (9651162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b96e7e6fda743d5f7965b21cd935f21266705317d6c6d7bd0274bf13e3c5777`  
		Last Modified: Fri, 11 Dec 2026 00:29:38 GMT  
		Size: 408.6 MB (408560774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a84fecf443940d41c03be47870d1bc8fcba7d153b449f9002d2c2dd35906be25`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 1.1 KB (1119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7679bd5c023ae7e1cfc8d92f0dc34cd9795f6a214710ac7197c34db26568490c`  
		Last Modified: Fri, 11 Dec 2026 00:29:31 GMT  
		Size: 4.0 KB (3959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4035efd36c6e920bd26f181642ef28967d3b406bf1b7fbb9ff77a27bcf7a75f`  
		Last Modified: Fri, 11 Dec 2026 00:29:32 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:ps-9.7.4-4` - unknown; unknown

```console
$ docker pull percona@sha256:75950c59d2a96c374cc92cf7eeea25d0298590c4843864c3596194e74a7c9a75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.0 KB (30006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3457203ffd1a5a6426ef61ea219bef3b2563845d4fb9d47e5044e81ea9891015`

```dockerfile
```

-	Layers:
	-	`sha256:bf31400b458bac2ef9dff500b4a568c8ce2d2ba659c4237f26d43930f48f31fb`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 30.0 KB (30006 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:psmdb-6.0`

```console
$ docker pull percona@sha256:8f839d54daca71a0c02c744eefbe2499b2c9101e63a14c95e60d6edda0cff5c1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-6.0` - linux; amd64

```console
$ docker pull percona@sha256:f2ac9bc4426bd04005519b52a365ba58746c03945f35019587199b2784f42945
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.8 MB (280804941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:809db2b8da0f8f77bd195e06d9414cd56a6937f6f75e2ec5dd57c358963308e6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Fri, 18 Dec 2026 21:26:56 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 18 Dec 2026 21:26:56 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 3E6D826D3FBAB389C2F38E34BC4D06A08D8B756F;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     gpg --batch --export --armor 3E6D826D3FBAB389C2F38E34BC4D06A08D8B756F > ${GNUPGHOME}/RPM-GPG-KEY-oracle;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9 ${GNUPGHOME}/RPM-GPG-KEY-oracle;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Fri, 18 Dec 2026 21:26:56 GMT
ENV PSMDB_VERSION=6.0.29-23
# Fri, 18 Dec 2026 21:26:56 GMT
ENV OS_VER=el9
# Fri, 18 Dec 2026 21:26:56 GMT
ENV FULL_PERCONA_VERSION=6.0.29-23.el9
# Fri, 18 Dec 2026 21:26:56 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Fri, 18 Dec 2026 21:26:56 GMT
ENV PSMDB_REPO=release
# Fri, 18 Dec 2026 21:26:56 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 18 Dec 2026 21:26:56 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 18 Dec 2026 21:26:56 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 18 Dec 2026 21:27:16 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-60 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_PERCONA_VERSION}         percona-mongodb-mongosh         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         libcap         krb5-libs         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-60/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Fri, 18 Dec 2026 21:27:16 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Fri, 18 Dec 2026 21:27:16 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Fri, 18 Dec 2026 21:27:16 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Fri, 18 Dec 2026 21:27:16 GMT
ENV GOSU_VERSION=1.11
# Fri, 18 Dec 2026 21:27:18 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Fri, 18 Dec 2026 21:27:18 GMT
VOLUME [/data/db]
# Fri, 18 Dec 2026 21:27:18 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Fri, 18 Dec 2026 21:27:18 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Fri, 18 Dec 2026 21:27:18 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 18 Dec 2026 21:27:18 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:27:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 18 Dec 2026 21:27:18 GMT
EXPOSE map[27017/tcp:{}]
# Fri, 18 Dec 2026 21:27:18 GMT
USER 1001
# Fri, 18 Dec 2026 21:27:18 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:029e903bcaeb18a6bc9d7e2f6641e3d70d6f91a75b7cb999c308f120d192167f`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 9.2 MB (9239739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8161a8b9d613212d00bb67bbe25bf85dfdab5824f992df68028565e6287feaa5`  
		Last Modified: Fri, 18 Dec 2026 21:27:50 GMT  
		Size: 230.0 MB (229982941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0de215c076b3372a5e138f12e716825929983d799bad33ec9f639beeda0f562`  
		Last Modified: Fri, 18 Dec 2026 21:27:44 GMT  
		Size: 1.7 KB (1677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a68a5a55a6d09e44c95d8274338ff35b45e1ea5e0572424faa2ff7cbaad12bca`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 4.1 KB (4073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdb38d5fe581c9ba806013779501066beeaed0a34b310a4aa499fd762f3a0ca8`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3014ab808aa4cef35f9ff79c23033cc01b9c093e366a16a1aa15c723ab5e96`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 914.5 KB (914519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0329c0998abe33e2125d55cecec89952999a9bd394dad23b2ec73a109f7eb500`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 13.2 KB (13204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df07b21a242c29e4194f9e69be8afee31f44ce536538ffe3089b2cd9485629f8`  
		Last Modified: Fri, 18 Dec 2026 21:27:47 GMT  
		Size: 4.0 KB (3961 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e18048f75bce89dd294078bf4c8857083ebceae5f87b62e517b009899c6f8250`  
		Last Modified: Fri, 18 Dec 2026 21:27:47 GMT  
		Size: 5.0 KB (4966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-6.0` - unknown; unknown

```console
$ docker pull percona@sha256:d1549aa47efb619cc90da60fece0e01f714ca6cf79b5bcc636aaec00e7c5718b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.9 KB (32938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:577e240871d4953ff401c83edd242d20cf4deaf769e7cddc53bc8dcf0d071eb9`

```dockerfile
```

-	Layers:
	-	`sha256:3d8873e45aaf6f3b0e14e4d5c6cfd1d1e8bcb7b810468bc2d3206ba0a4f9657c`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 32.9 KB (32938 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:psmdb-6.0.29`

```console
$ docker pull percona@sha256:8f839d54daca71a0c02c744eefbe2499b2c9101e63a14c95e60d6edda0cff5c1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-6.0.29` - linux; amd64

```console
$ docker pull percona@sha256:f2ac9bc4426bd04005519b52a365ba58746c03945f35019587199b2784f42945
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.8 MB (280804941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:809db2b8da0f8f77bd195e06d9414cd56a6937f6f75e2ec5dd57c358963308e6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Fri, 18 Dec 2026 21:26:56 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 18 Dec 2026 21:26:56 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 3E6D826D3FBAB389C2F38E34BC4D06A08D8B756F;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     gpg --batch --export --armor 3E6D826D3FBAB389C2F38E34BC4D06A08D8B756F > ${GNUPGHOME}/RPM-GPG-KEY-oracle;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9 ${GNUPGHOME}/RPM-GPG-KEY-oracle;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Fri, 18 Dec 2026 21:26:56 GMT
ENV PSMDB_VERSION=6.0.29-23
# Fri, 18 Dec 2026 21:26:56 GMT
ENV OS_VER=el9
# Fri, 18 Dec 2026 21:26:56 GMT
ENV FULL_PERCONA_VERSION=6.0.29-23.el9
# Fri, 18 Dec 2026 21:26:56 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Fri, 18 Dec 2026 21:26:56 GMT
ENV PSMDB_REPO=release
# Fri, 18 Dec 2026 21:26:56 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 18 Dec 2026 21:26:56 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 18 Dec 2026 21:26:56 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 18 Dec 2026 21:27:16 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-60 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_PERCONA_VERSION}         percona-mongodb-mongosh         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         libcap         krb5-libs         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-60/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Fri, 18 Dec 2026 21:27:16 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Fri, 18 Dec 2026 21:27:16 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Fri, 18 Dec 2026 21:27:16 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Fri, 18 Dec 2026 21:27:16 GMT
ENV GOSU_VERSION=1.11
# Fri, 18 Dec 2026 21:27:18 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Fri, 18 Dec 2026 21:27:18 GMT
VOLUME [/data/db]
# Fri, 18 Dec 2026 21:27:18 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Fri, 18 Dec 2026 21:27:18 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Fri, 18 Dec 2026 21:27:18 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 18 Dec 2026 21:27:18 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:27:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 18 Dec 2026 21:27:18 GMT
EXPOSE map[27017/tcp:{}]
# Fri, 18 Dec 2026 21:27:18 GMT
USER 1001
# Fri, 18 Dec 2026 21:27:18 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:029e903bcaeb18a6bc9d7e2f6641e3d70d6f91a75b7cb999c308f120d192167f`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 9.2 MB (9239739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8161a8b9d613212d00bb67bbe25bf85dfdab5824f992df68028565e6287feaa5`  
		Last Modified: Fri, 18 Dec 2026 21:27:50 GMT  
		Size: 230.0 MB (229982941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0de215c076b3372a5e138f12e716825929983d799bad33ec9f639beeda0f562`  
		Last Modified: Fri, 18 Dec 2026 21:27:44 GMT  
		Size: 1.7 KB (1677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a68a5a55a6d09e44c95d8274338ff35b45e1ea5e0572424faa2ff7cbaad12bca`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 4.1 KB (4073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdb38d5fe581c9ba806013779501066beeaed0a34b310a4aa499fd762f3a0ca8`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3014ab808aa4cef35f9ff79c23033cc01b9c093e366a16a1aa15c723ab5e96`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 914.5 KB (914519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0329c0998abe33e2125d55cecec89952999a9bd394dad23b2ec73a109f7eb500`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 13.2 KB (13204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df07b21a242c29e4194f9e69be8afee31f44ce536538ffe3089b2cd9485629f8`  
		Last Modified: Fri, 18 Dec 2026 21:27:47 GMT  
		Size: 4.0 KB (3961 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e18048f75bce89dd294078bf4c8857083ebceae5f87b62e517b009899c6f8250`  
		Last Modified: Fri, 18 Dec 2026 21:27:47 GMT  
		Size: 5.0 KB (4966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-6.0.29` - unknown; unknown

```console
$ docker pull percona@sha256:d1549aa47efb619cc90da60fece0e01f714ca6cf79b5bcc636aaec00e7c5718b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.9 KB (32938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:577e240871d4953ff401c83edd242d20cf4deaf769e7cddc53bc8dcf0d071eb9`

```dockerfile
```

-	Layers:
	-	`sha256:3d8873e45aaf6f3b0e14e4d5c6cfd1d1e8bcb7b810468bc2d3206ba0a4f9657c`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 32.9 KB (32938 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:psmdb-7.0`

```console
$ docker pull percona@sha256:edbb2d142931575216ccf558de75e006f7aac5f0d9b7687c61aad56cf0e17044
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-7.0` - linux; amd64

```console
$ docker pull percona@sha256:9eefe83bf44dcfe6daf828ec637e15580f174ca4b4c35353c72860398961bf3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **305.3 MB (305291050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:659969fec7504f435cb6dcb0c6aa1b09c01b42f0b1f6fff186a3c410855d7359`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Fri, 18 Dec 2026 21:26:46 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 18 Dec 2026 21:26:46 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Fri, 18 Dec 2026 21:26:46 GMT
ENV PSMDB_VERSION=7.0.45-24
# Fri, 18 Dec 2026 21:26:46 GMT
ENV OS_VER=el9
# Fri, 18 Dec 2026 21:26:46 GMT
ENV FULL_PERCONA_VERSION=7.0.45-24.el9
# Fri, 18 Dec 2026 21:26:46 GMT
ENV MONGO_TOOLS_VERSION=100.19.1-2
# Fri, 18 Dec 2026 21:26:46 GMT
ENV FULL_MONGO_TOOLS_VERSION=100.19.1-2.el9
# Fri, 18 Dec 2026 21:26:46 GMT
ENV MONGOSH_VERSION=2.13.0-1
# Fri, 18 Dec 2026 21:26:46 GMT
ENV FULL_MONGOSH_VERSION=2.13.0-1.el9
# Fri, 18 Dec 2026 21:26:46 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Fri, 18 Dec 2026 21:26:46 GMT
ENV PSMDB_REPO=release
# Fri, 18 Dec 2026 21:26:46 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 18 Dec 2026 21:26:46 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 18 Dec 2026 21:26:46 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 18 Dec 2026 21:27:06 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-70 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_MONGO_TOOLS_VERSION}         percona-mongodb-mongosh-${FULL_MONGOSH_VERSION}         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         krb5-libs         curl-minimal         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-70/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Fri, 18 Dec 2026 21:27:07 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Fri, 18 Dec 2026 21:27:07 GMT
ENV GOSU_VERSION=1.11
# Fri, 18 Dec 2026 21:27:08 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Fri, 18 Dec 2026 21:27:08 GMT
VOLUME [/data/db]
# Fri, 18 Dec 2026 21:27:09 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Fri, 18 Dec 2026 21:27:09 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Fri, 18 Dec 2026 21:27:09 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 18 Dec 2026 21:27:09 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:27:09 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 18 Dec 2026 21:27:09 GMT
EXPOSE map[27017/tcp:{}]
# Fri, 18 Dec 2026 21:27:09 GMT
USER 1001
# Fri, 18 Dec 2026 21:27:09 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df64b75d3af3a37e436bcd8bd16e8f9b018c80fa965b16e0bc4b89009005c5f1`  
		Last Modified: Fri, 18 Dec 2026 21:27:40 GMT  
		Size: 9.2 MB (9235454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c68c4853597c998fe0505c9e1bdfb4865239b0eea81198ff1448588777ec67f4`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 254.5 MB (254473341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6e6e4a7b2c48b0766c07def5f4ffc1fb79bb23f3bc5297f9256103be8dd827d`  
		Last Modified: Fri, 18 Dec 2026 21:27:40 GMT  
		Size: 1.7 KB (1676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357b203da4d555ba19697321000cb3f23c97ead6f38fbdd7c7c4b87f3d56029e`  
		Last Modified: Fri, 18 Dec 2026 21:27:40 GMT  
		Size: 4.1 KB (4072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9183f31f467696f7a6d12e10546df65a01e6649a00453ea297221b7d3c1a0d09`  
		Last Modified: Fri, 18 Dec 2026 21:27:41 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:381d127f248e1f668368100f81508c7e48db2abb3b0eb7817e326c40504ac5bb`  
		Last Modified: Fri, 18 Dec 2026 21:27:41 GMT  
		Size: 914.5 KB (914517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:860cbb1b41dea8e800d4df13a3c6ddeeff2c16c14c614453132820428a0ccab2`  
		Last Modified: Fri, 18 Dec 2026 21:27:41 GMT  
		Size: 13.2 KB (13204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa548e725d99c635f192fce4a199d1db9c5da8a606c1da921095073c82c5a16a`  
		Last Modified: Fri, 18 Dec 2026 21:27:42 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c78969731623b4288e780ff889458b29a0bf5167a04dbffe51e0eb6542c62bf2`  
		Last Modified: Fri, 18 Dec 2026 21:27:42 GMT  
		Size: 5.0 KB (4967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-7.0` - unknown; unknown

```console
$ docker pull percona@sha256:4a90b3fcf9a256492c6280221b9e671db2b8af26993c7ab4cce0a3311b1e4d94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.7 KB (33662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c9d90b4ef1d262878f3a31e33fa5623f74e24f0b74a38b2fb71b88545eba45b`

```dockerfile
```

-	Layers:
	-	`sha256:591f3695fca7e48ee6e53f33ca09321f060fd425d91c2b43ee0f98bf01b05cba`  
		Last Modified: Fri, 18 Dec 2026 21:27:39 GMT  
		Size: 33.7 KB (33662 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:psmdb-7.0.45`

```console
$ docker pull percona@sha256:edbb2d142931575216ccf558de75e006f7aac5f0d9b7687c61aad56cf0e17044
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-7.0.45` - linux; amd64

```console
$ docker pull percona@sha256:9eefe83bf44dcfe6daf828ec637e15580f174ca4b4c35353c72860398961bf3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **305.3 MB (305291050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:659969fec7504f435cb6dcb0c6aa1b09c01b42f0b1f6fff186a3c410855d7359`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Fri, 18 Dec 2026 21:26:46 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 18 Dec 2026 21:26:46 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Fri, 18 Dec 2026 21:26:46 GMT
ENV PSMDB_VERSION=7.0.45-24
# Fri, 18 Dec 2026 21:26:46 GMT
ENV OS_VER=el9
# Fri, 18 Dec 2026 21:26:46 GMT
ENV FULL_PERCONA_VERSION=7.0.45-24.el9
# Fri, 18 Dec 2026 21:26:46 GMT
ENV MONGO_TOOLS_VERSION=100.19.1-2
# Fri, 18 Dec 2026 21:26:46 GMT
ENV FULL_MONGO_TOOLS_VERSION=100.19.1-2.el9
# Fri, 18 Dec 2026 21:26:46 GMT
ENV MONGOSH_VERSION=2.13.0-1
# Fri, 18 Dec 2026 21:26:46 GMT
ENV FULL_MONGOSH_VERSION=2.13.0-1.el9
# Fri, 18 Dec 2026 21:26:46 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Fri, 18 Dec 2026 21:26:46 GMT
ENV PSMDB_REPO=release
# Fri, 18 Dec 2026 21:26:46 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 18 Dec 2026 21:26:46 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 18 Dec 2026 21:26:46 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 18 Dec 2026 21:27:06 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-70 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_MONGO_TOOLS_VERSION}         percona-mongodb-mongosh-${FULL_MONGOSH_VERSION}         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         krb5-libs         curl-minimal         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-70/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Fri, 18 Dec 2026 21:27:07 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Fri, 18 Dec 2026 21:27:07 GMT
ENV GOSU_VERSION=1.11
# Fri, 18 Dec 2026 21:27:08 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Fri, 18 Dec 2026 21:27:08 GMT
VOLUME [/data/db]
# Fri, 18 Dec 2026 21:27:09 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Fri, 18 Dec 2026 21:27:09 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Fri, 18 Dec 2026 21:27:09 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 18 Dec 2026 21:27:09 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:27:09 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 18 Dec 2026 21:27:09 GMT
EXPOSE map[27017/tcp:{}]
# Fri, 18 Dec 2026 21:27:09 GMT
USER 1001
# Fri, 18 Dec 2026 21:27:09 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df64b75d3af3a37e436bcd8bd16e8f9b018c80fa965b16e0bc4b89009005c5f1`  
		Last Modified: Fri, 18 Dec 2026 21:27:40 GMT  
		Size: 9.2 MB (9235454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c68c4853597c998fe0505c9e1bdfb4865239b0eea81198ff1448588777ec67f4`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 254.5 MB (254473341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6e6e4a7b2c48b0766c07def5f4ffc1fb79bb23f3bc5297f9256103be8dd827d`  
		Last Modified: Fri, 18 Dec 2026 21:27:40 GMT  
		Size: 1.7 KB (1676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357b203da4d555ba19697321000cb3f23c97ead6f38fbdd7c7c4b87f3d56029e`  
		Last Modified: Fri, 18 Dec 2026 21:27:40 GMT  
		Size: 4.1 KB (4072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9183f31f467696f7a6d12e10546df65a01e6649a00453ea297221b7d3c1a0d09`  
		Last Modified: Fri, 18 Dec 2026 21:27:41 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:381d127f248e1f668368100f81508c7e48db2abb3b0eb7817e326c40504ac5bb`  
		Last Modified: Fri, 18 Dec 2026 21:27:41 GMT  
		Size: 914.5 KB (914517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:860cbb1b41dea8e800d4df13a3c6ddeeff2c16c14c614453132820428a0ccab2`  
		Last Modified: Fri, 18 Dec 2026 21:27:41 GMT  
		Size: 13.2 KB (13204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa548e725d99c635f192fce4a199d1db9c5da8a606c1da921095073c82c5a16a`  
		Last Modified: Fri, 18 Dec 2026 21:27:42 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c78969731623b4288e780ff889458b29a0bf5167a04dbffe51e0eb6542c62bf2`  
		Last Modified: Fri, 18 Dec 2026 21:27:42 GMT  
		Size: 5.0 KB (4967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-7.0.45` - unknown; unknown

```console
$ docker pull percona@sha256:4a90b3fcf9a256492c6280221b9e671db2b8af26993c7ab4cce0a3311b1e4d94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.7 KB (33662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c9d90b4ef1d262878f3a31e33fa5623f74e24f0b74a38b2fb71b88545eba45b`

```dockerfile
```

-	Layers:
	-	`sha256:591f3695fca7e48ee6e53f33ca09321f060fd425d91c2b43ee0f98bf01b05cba`  
		Last Modified: Fri, 18 Dec 2026 21:27:39 GMT  
		Size: 33.7 KB (33662 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:psmdb-8.0`

```console
$ docker pull percona@sha256:1e91050ddd54c77dd17929f0473072fcef67da80a0ab22cdadc2be1d6ea60076
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-8.0` - linux; amd64

```console
$ docker pull percona@sha256:452e1eb636ae2e128bc41d1c6aa64db187dedc50260471e89d6772e5b7a89cbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.7 MB (325698434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c5a8bff1a2497af963c2934755ac6254985c4d6753f94ba0361ce4c3f548fb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Fri, 18 Dec 2026 21:26:37 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 18 Dec 2026 21:26:37 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Fri, 18 Dec 2026 21:26:37 GMT
ENV PSMDB_VERSION=8.0.34-15
# Fri, 18 Dec 2026 21:26:37 GMT
ENV OS_VER=el9
# Fri, 18 Dec 2026 21:26:37 GMT
ENV FULL_PERCONA_VERSION=8.0.34-15.el9
# Fri, 18 Dec 2026 21:26:37 GMT
ENV MONGO_TOOLS_VERSION=100.19.1-2
# Fri, 18 Dec 2026 21:26:37 GMT
ENV FULL_MONGO_TOOLS_VERSION=100.19.1-2.el9
# Fri, 18 Dec 2026 21:26:37 GMT
ENV MONGOSH_VERSION=2.13.0-1
# Fri, 18 Dec 2026 21:26:37 GMT
ENV FULL_MONGOSH_VERSION=2.13.0-1.el9
# Fri, 18 Dec 2026 21:26:37 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Fri, 18 Dec 2026 21:26:37 GMT
ENV PSMDB_REPO=release
# Fri, 18 Dec 2026 21:26:37 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Fri, 18 Dec 2026 21:26:37 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 18 Dec 2026 21:26:37 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 18 Dec 2026 21:26:37 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 18 Dec 2026 21:26:58 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-80 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_MONGO_TOOLS_VERSION}         percona-mongodb-mongosh-${FULL_MONGOSH_VERSION}         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         krb5-libs         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-80/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
ENV GOSU_VERSION=1.11
# Fri, 18 Dec 2026 21:27:00 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Fri, 18 Dec 2026 21:27:00 GMT
VOLUME [/data/db]
# Fri, 18 Dec 2026 21:27:00 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Fri, 18 Dec 2026 21:27:01 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Fri, 18 Dec 2026 21:27:01 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 18 Dec 2026 21:27:01 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:27:01 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 18 Dec 2026 21:27:01 GMT
EXPOSE map[27017/tcp:{}]
# Fri, 18 Dec 2026 21:27:01 GMT
USER 1001
# Fri, 18 Dec 2026 21:27:01 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57b7f9c104f813f9f824daad0b63dda7d1adeb23f93c3fe07da9ada029f9fad`  
		Last Modified: Fri, 18 Dec 2026 21:27:31 GMT  
		Size: 9.2 MB (9235458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:419ca033b2ed45b961c08c62fcc17513b1d2ab48adae80c363360dcf6a111e89`  
		Last Modified: Fri, 18 Dec 2026 21:27:37 GMT  
		Size: 274.9 MB (274880722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96120ee9923844de4b97c9587d3b30d80b566ea7866b6549339a61d3f1118a51`  
		Last Modified: Fri, 18 Dec 2026 21:27:31 GMT  
		Size: 1.7 KB (1677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a5c58e34584ae2976e2f885cb4662c97d323749b12c1e46165fc25b040a099`  
		Last Modified: Fri, 18 Dec 2026 21:27:31 GMT  
		Size: 4.1 KB (4073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ff19f399ae355754d03bde0ae8dd56d0f351b845effce276b3a505e04a4f41f`  
		Last Modified: Fri, 18 Dec 2026 21:27:32 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a55c4474eca6c1b6331f77c7fe6a29f2b061cab083512c1f945d9a24c4ff5aaa`  
		Last Modified: Fri, 18 Dec 2026 21:27:32 GMT  
		Size: 914.5 KB (914517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab5432bf99fc086c18bea945820d94c3bdff276e2ef23424414472d05ebd70c1`  
		Last Modified: Fri, 18 Dec 2026 21:27:33 GMT  
		Size: 13.2 KB (13202 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd7e82b0e883a6fb52a2cec47840016e1b70c0deaa52c995b4628baee4d008f3`  
		Last Modified: Fri, 18 Dec 2026 21:27:33 GMT  
		Size: 4.0 KB (3959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4937355116e45fd67e5472e1f99a87ca63c10bec28d77d6d6480d0614eb6770c`  
		Last Modified: Fri, 18 Dec 2026 21:27:34 GMT  
		Size: 5.0 KB (4965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-8.0` - unknown; unknown

```console
$ docker pull percona@sha256:a165acf096c8851aa20513a03fed37c44d7fd0a4494199d809e9bb53b02b40af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 KB (33868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:400582ac0d716cbb70a9b2f0ab430f2c2a959ba44c044aaa212c73db2a217df9`

```dockerfile
```

-	Layers:
	-	`sha256:68f5e00332d1364b3ebb54475b62c2670c9eb923ac00138556ae6ca641032294`  
		Last Modified: Fri, 18 Dec 2026 21:27:31 GMT  
		Size: 33.9 KB (33868 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:psmdb-8.0.34`

```console
$ docker pull percona@sha256:1e91050ddd54c77dd17929f0473072fcef67da80a0ab22cdadc2be1d6ea60076
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-8.0.34` - linux; amd64

```console
$ docker pull percona@sha256:452e1eb636ae2e128bc41d1c6aa64db187dedc50260471e89d6772e5b7a89cbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.7 MB (325698434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90c5a8bff1a2497af963c2934755ac6254985c4d6753f94ba0361ce4c3f548fb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Fri, 18 Dec 2026 21:26:37 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 18 Dec 2026 21:26:37 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Fri, 18 Dec 2026 21:26:37 GMT
ENV PSMDB_VERSION=8.0.34-15
# Fri, 18 Dec 2026 21:26:37 GMT
ENV OS_VER=el9
# Fri, 18 Dec 2026 21:26:37 GMT
ENV FULL_PERCONA_VERSION=8.0.34-15.el9
# Fri, 18 Dec 2026 21:26:37 GMT
ENV MONGO_TOOLS_VERSION=100.19.1-2
# Fri, 18 Dec 2026 21:26:37 GMT
ENV FULL_MONGO_TOOLS_VERSION=100.19.1-2.el9
# Fri, 18 Dec 2026 21:26:37 GMT
ENV MONGOSH_VERSION=2.13.0-1
# Fri, 18 Dec 2026 21:26:37 GMT
ENV FULL_MONGOSH_VERSION=2.13.0-1.el9
# Fri, 18 Dec 2026 21:26:37 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Fri, 18 Dec 2026 21:26:37 GMT
ENV PSMDB_REPO=release
# Fri, 18 Dec 2026 21:26:37 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Fri, 18 Dec 2026 21:26:37 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 18 Dec 2026 21:26:37 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 18 Dec 2026 21:26:37 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 18 Dec 2026 21:26:58 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-80 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_MONGO_TOOLS_VERSION}         percona-mongodb-mongosh-${FULL_MONGOSH_VERSION}         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         krb5-libs         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-80/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
ENV GOSU_VERSION=1.11
# Fri, 18 Dec 2026 21:27:00 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Fri, 18 Dec 2026 21:27:00 GMT
VOLUME [/data/db]
# Fri, 18 Dec 2026 21:27:00 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Fri, 18 Dec 2026 21:27:01 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Fri, 18 Dec 2026 21:27:01 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 18 Dec 2026 21:27:01 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:27:01 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 18 Dec 2026 21:27:01 GMT
EXPOSE map[27017/tcp:{}]
# Fri, 18 Dec 2026 21:27:01 GMT
USER 1001
# Fri, 18 Dec 2026 21:27:01 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57b7f9c104f813f9f824daad0b63dda7d1adeb23f93c3fe07da9ada029f9fad`  
		Last Modified: Fri, 18 Dec 2026 21:27:31 GMT  
		Size: 9.2 MB (9235458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:419ca033b2ed45b961c08c62fcc17513b1d2ab48adae80c363360dcf6a111e89`  
		Last Modified: Fri, 18 Dec 2026 21:27:37 GMT  
		Size: 274.9 MB (274880722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96120ee9923844de4b97c9587d3b30d80b566ea7866b6549339a61d3f1118a51`  
		Last Modified: Fri, 18 Dec 2026 21:27:31 GMT  
		Size: 1.7 KB (1677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a5c58e34584ae2976e2f885cb4662c97d323749b12c1e46165fc25b040a099`  
		Last Modified: Fri, 18 Dec 2026 21:27:31 GMT  
		Size: 4.1 KB (4073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ff19f399ae355754d03bde0ae8dd56d0f351b845effce276b3a505e04a4f41f`  
		Last Modified: Fri, 18 Dec 2026 21:27:32 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a55c4474eca6c1b6331f77c7fe6a29f2b061cab083512c1f945d9a24c4ff5aaa`  
		Last Modified: Fri, 18 Dec 2026 21:27:32 GMT  
		Size: 914.5 KB (914517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab5432bf99fc086c18bea945820d94c3bdff276e2ef23424414472d05ebd70c1`  
		Last Modified: Fri, 18 Dec 2026 21:27:33 GMT  
		Size: 13.2 KB (13202 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd7e82b0e883a6fb52a2cec47840016e1b70c0deaa52c995b4628baee4d008f3`  
		Last Modified: Fri, 18 Dec 2026 21:27:33 GMT  
		Size: 4.0 KB (3959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4937355116e45fd67e5472e1f99a87ca63c10bec28d77d6d6480d0614eb6770c`  
		Last Modified: Fri, 18 Dec 2026 21:27:34 GMT  
		Size: 5.0 KB (4965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-8.0.34` - unknown; unknown

```console
$ docker pull percona@sha256:a165acf096c8851aa20513a03fed37c44d7fd0a4494199d809e9bb53b02b40af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 KB (33868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:400582ac0d716cbb70a9b2f0ab430f2c2a959ba44c044aaa212c73db2a217df9`

```dockerfile
```

-	Layers:
	-	`sha256:68f5e00332d1364b3ebb54475b62c2670c9eb923ac00138556ae6ca641032294`  
		Last Modified: Fri, 18 Dec 2026 21:27:31 GMT  
		Size: 33.9 KB (33868 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:psmdb-8.3`

```console
$ docker pull percona@sha256:8ba730396c5c974c787ca41e6bdfca8219bae4cc090266ae8047e260eaa46220
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-8.3` - linux; amd64

```console
$ docker pull percona@sha256:ebea88bfe6ec265c26c17f50b86b1b2351b96cf269dcdd620b8e27aa216d44d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **393.9 MB (393920132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0866aff34ee3e726d62c469031d8004c894ca3268c898688f0339082c7281f78`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Fri, 18 Dec 2026 21:26:39 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 18 Dec 2026 21:26:39 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Fri, 18 Dec 2026 21:26:39 GMT
ENV PSMDB_VERSION=8.3.13-4
# Fri, 18 Dec 2026 21:26:39 GMT
ENV OS_VER=el9
# Fri, 18 Dec 2026 21:26:39 GMT
ENV FULL_PERCONA_VERSION=8.3.13-4.el9
# Fri, 18 Dec 2026 21:26:39 GMT
ENV MONGO_TOOLS_VERSION=100.19.1-2
# Fri, 18 Dec 2026 21:26:39 GMT
ENV FULL_MONGO_TOOLS_VERSION=100.19.1-2.el9
# Fri, 18 Dec 2026 21:26:39 GMT
ENV MONGOSH_VERSION=2.13.0-1
# Fri, 18 Dec 2026 21:26:39 GMT
ENV FULL_MONGOSH_VERSION=2.13.0-1.el9
# Fri, 18 Dec 2026 21:26:39 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Fri, 18 Dec 2026 21:26:39 GMT
ENV PSMDB_REPO=release
# Fri, 18 Dec 2026 21:26:39 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Fri, 18 Dec 2026 21:26:39 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 18 Dec 2026 21:26:39 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 18 Dec 2026 21:26:39 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 18 Dec 2026 21:27:04 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-83 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_MONGO_TOOLS_VERSION}         percona-mongodb-mongosh-${FULL_MONGOSH_VERSION}         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         krb5-libs         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-83/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Fri, 18 Dec 2026 21:27:04 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Fri, 18 Dec 2026 21:27:04 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Fri, 18 Dec 2026 21:27:04 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Fri, 18 Dec 2026 21:27:04 GMT
ENV GOSU_VERSION=1.11
# Fri, 18 Dec 2026 21:27:06 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
VOLUME [/data/db]
# Fri, 18 Dec 2026 21:27:06 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 18 Dec 2026 21:27:06 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 18 Dec 2026 21:27:06 GMT
EXPOSE map[27017/tcp:{}]
# Fri, 18 Dec 2026 21:27:06 GMT
USER 1001
# Fri, 18 Dec 2026 21:27:06 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa41053d9940090dd8c95e349ff0a417cb5a8bba57f0b7a92ca27f73b7678200`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 9.2 MB (9235449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:686f1bd2c343e199eeb5d3a829abff2d6033a4a806b56065f20b8ad841c23bec`  
		Last Modified: Fri, 18 Dec 2026 21:27:51 GMT  
		Size: 343.1 MB (343102437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e27198bda3e83169f57bb627601e9f4a42da9b4a68d9cbf03a1e1c1b3189027`  
		Last Modified: Fri, 18 Dec 2026 21:27:44 GMT  
		Size: 1.7 KB (1676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbbd662f52a34efb6af4112626c7c423b14a82a3c22f8c4be99b22fb85f6a956`  
		Last Modified: Fri, 18 Dec 2026 21:27:44 GMT  
		Size: 4.1 KB (4071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cf2a6504a7c358bf25de168c7b4bf1d20151ebfd0b945a50ad1058fa7e7e53b`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddf469212021c32372c063d7d8f0bafd93ff0849c5052715303b712b70a71a3a`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 914.5 KB (914516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f223b9c2017f4801e931a555d9ac9419f0ccdc4a31fb478ed062e408990a7845`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 13.2 KB (13204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1024c64eb5c15a1d79e05dc7a2e292dd1dc4c9665c13f291ee353a7c41258fe`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 4.0 KB (3960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fc3e9200899c7dba90a1fae71aab074f87b921f949d2de67fc02a8deb1d937c`  
		Last Modified: Fri, 18 Dec 2026 21:27:47 GMT  
		Size: 5.0 KB (4958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-8.3` - unknown; unknown

```console
$ docker pull percona@sha256:2ca345dce70ce0736c9a109df76cc9b5100052a467b1c9d0e9ec1f859e01130b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 KB (33857 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c58b6c83085169ea3a3c74719ffa1d639db92c445c71f578412e0de6e8e3f280`

```dockerfile
```

-	Layers:
	-	`sha256:89bcb9c4fad3779b4cda83527503be98323a1edb78a59fdb5d3483ad3591a85e`  
		Last Modified: Fri, 18 Dec 2026 21:27:44 GMT  
		Size: 33.9 KB (33857 bytes)  
		MIME: application/vnd.in-toto+json

## `percona:psmdb-8.3.13`

```console
$ docker pull percona@sha256:8ba730396c5c974c787ca41e6bdfca8219bae4cc090266ae8047e260eaa46220
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-8.3.13` - linux; amd64

```console
$ docker pull percona@sha256:ebea88bfe6ec265c26c17f50b86b1b2351b96cf269dcdd620b8e27aa216d44d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **393.9 MB (393920132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0866aff34ee3e726d62c469031d8004c894ca3268c898688f0339082c7281f78`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Fri, 18 Dec 2026 21:26:39 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 18 Dec 2026 21:26:39 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Fri, 18 Dec 2026 21:26:39 GMT
ENV PSMDB_VERSION=8.3.13-4
# Fri, 18 Dec 2026 21:26:39 GMT
ENV OS_VER=el9
# Fri, 18 Dec 2026 21:26:39 GMT
ENV FULL_PERCONA_VERSION=8.3.13-4.el9
# Fri, 18 Dec 2026 21:26:39 GMT
ENV MONGO_TOOLS_VERSION=100.19.1-2
# Fri, 18 Dec 2026 21:26:39 GMT
ENV FULL_MONGO_TOOLS_VERSION=100.19.1-2.el9
# Fri, 18 Dec 2026 21:26:39 GMT
ENV MONGOSH_VERSION=2.13.0-1
# Fri, 18 Dec 2026 21:26:39 GMT
ENV FULL_MONGOSH_VERSION=2.13.0-1.el9
# Fri, 18 Dec 2026 21:26:39 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Fri, 18 Dec 2026 21:26:39 GMT
ENV PSMDB_REPO=release
# Fri, 18 Dec 2026 21:26:39 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Fri, 18 Dec 2026 21:26:39 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 18 Dec 2026 21:26:39 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 18 Dec 2026 21:26:39 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 18 Dec 2026 21:27:04 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-83 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_MONGO_TOOLS_VERSION}         percona-mongodb-mongosh-${FULL_MONGOSH_VERSION}         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         krb5-libs         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-83/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Fri, 18 Dec 2026 21:27:04 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Fri, 18 Dec 2026 21:27:04 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Fri, 18 Dec 2026 21:27:04 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Fri, 18 Dec 2026 21:27:04 GMT
ENV GOSU_VERSION=1.11
# Fri, 18 Dec 2026 21:27:06 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
VOLUME [/data/db]
# Fri, 18 Dec 2026 21:27:06 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 18 Dec 2026 21:27:06 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:27:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 18 Dec 2026 21:27:06 GMT
EXPOSE map[27017/tcp:{}]
# Fri, 18 Dec 2026 21:27:06 GMT
USER 1001
# Fri, 18 Dec 2026 21:27:06 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa41053d9940090dd8c95e349ff0a417cb5a8bba57f0b7a92ca27f73b7678200`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 9.2 MB (9235449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:686f1bd2c343e199eeb5d3a829abff2d6033a4a806b56065f20b8ad841c23bec`  
		Last Modified: Fri, 18 Dec 2026 21:27:51 GMT  
		Size: 343.1 MB (343102437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e27198bda3e83169f57bb627601e9f4a42da9b4a68d9cbf03a1e1c1b3189027`  
		Last Modified: Fri, 18 Dec 2026 21:27:44 GMT  
		Size: 1.7 KB (1676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbbd662f52a34efb6af4112626c7c423b14a82a3c22f8c4be99b22fb85f6a956`  
		Last Modified: Fri, 18 Dec 2026 21:27:44 GMT  
		Size: 4.1 KB (4071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cf2a6504a7c358bf25de168c7b4bf1d20151ebfd0b945a50ad1058fa7e7e53b`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddf469212021c32372c063d7d8f0bafd93ff0849c5052715303b712b70a71a3a`  
		Last Modified: Fri, 18 Dec 2026 21:27:45 GMT  
		Size: 914.5 KB (914516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f223b9c2017f4801e931a555d9ac9419f0ccdc4a31fb478ed062e408990a7845`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 13.2 KB (13204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1024c64eb5c15a1d79e05dc7a2e292dd1dc4c9665c13f291ee353a7c41258fe`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 4.0 KB (3960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fc3e9200899c7dba90a1fae71aab074f87b921f949d2de67fc02a8deb1d937c`  
		Last Modified: Fri, 18 Dec 2026 21:27:47 GMT  
		Size: 5.0 KB (4958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-8.3.13` - unknown; unknown

```console
$ docker pull percona@sha256:2ca345dce70ce0736c9a109df76cc9b5100052a467b1c9d0e9ec1f859e01130b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 KB (33857 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c58b6c83085169ea3a3c74719ffa1d639db92c445c71f578412e0de6e8e3f280`

```dockerfile
```

-	Layers:
	-	`sha256:89bcb9c4fad3779b4cda83527503be98323a1edb78a59fdb5d3483ad3591a85e`  
		Last Modified: Fri, 18 Dec 2026 21:27:44 GMT  
		Size: 33.9 KB (33857 bytes)  
		MIME: application/vnd.in-toto+json
