## `percona:ps-8.0.46-37`

```console
$ docker pull percona@sha256:06a96d74efa424730e29cf0208f84d14df46622e7b29264a70d7c759a53401da
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:ps-8.0.46-37` - linux; amd64

```console
$ docker pull percona@sha256:800ae7991ed582a427b2efacb4f1ea786bdca8db612fc453ea9275c85f367cea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.8 MB (411809445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ca5a48c0f73b74c7cc6e30e34b43595b20647542d3aa1c94b1b0ee1e619257f`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:00:24 GMT
ENV container oci
# Tue, 01 Dec 2026 05:00:24 GMT
COPY dir:a3c501da010686c881d8ec5dad8b52a94212e6f3e0768453f50ac11c3576e5f3 in /      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:00:25 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T04:59:56Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T04:59:56Z" "architecture"="x86_64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T04:59:56Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:36:24 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Tue, 01 Dec 2026 18:36:24 GMT
RUN set -ex;     groupadd -g 1001 mysql;     useradd -u 1001 -r -g 1001 -s /sbin/nologin         -m -c "Default Application User" mysql # buildkit
# Tue, 01 Dec 2026 18:36:24 GMT
ENV PS_VERSION=8.0.46-37.1
# Tue, 01 Dec 2026 18:36:24 GMT
ENV MYSQL_SHELL_VERSION=8.0.46-1
# Tue, 01 Dec 2026 18:36:24 GMT
ENV OS_VER=el9
# Tue, 01 Dec 2026 18:36:24 GMT
ENV FULL_PERCONA_VERSION=8.0.46-37.1.el9
# Tue, 01 Dec 2026 18:36:24 GMT
ENV FULL_MYSQL_SHELL_VERSION=8.0.46-1.el9
# Tue, 01 Dec 2026 18:36:24 GMT
ENV PS_REPO=testing
# Tue, 01 Dec 2026 18:36:24 GMT
ENV PS_TELEMETRY_VERSION=8.0.46-37-1
# Tue, 01 Dec 2026 18:36:24 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Tue, 01 Dec 2026 18:36:24 GMT
ENV KEY_RPM_DOWNLOAD_SHA256=fcf0eab4f05a1c0de6363ac4b707600a27a9d774e9b491059e59e6921b255a84
# Tue, 01 Dec 2026 18:36:24 GMT
ENV CALL_HOME_VERSION=0.1
# Tue, 01 Dec 2026 18:36:24 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Tue, 01 Dec 2026 18:36:34 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY;     percona-release disable all;     percona-release enable ps-80 ${PS_REPO};     percona-release enable mysql-shell ${PS_REPO};     curl -O https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9;     echo "$KEY_RPM_DOWNLOAD_SHA256 RPM-GPG-KEY-EPEL-9" | sha256sum --strict --check;     rpm --import RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/jemalloc.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/j/jemalloc-5.2.1-2.el9.x86_64.rpm;     curl -Lf -o /tmp/gflags.rpm https://rpmfind.net/linux/epel/9/Everything/x86_64/Packages/g/gflags-2.2.2-9.el9.x86_64.rpm;     rpmkeys --checksig /tmp/gflags.rpm /tmp/jemalloc.rpm;     rpm -i /tmp/jemalloc.rpm;     rpm -i /tmp/gflags.rpm;     rm -f /tmp/gflags.rpm /tmp/jemalloc.rpm # buildkit
# Tue, 01 Dec 2026 18:37:08 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     rpm -e --nodeps tzdata;     microdnf -y install         hostname         tzdata         jemalloc         which         cracklib-dicts         tar         policycoreutils;     microdnf -y update         libnghttp2         openssh         python3-setuptools-wheel         krb5-libs         pam         python3;         microdnf -y install         percona-server-server-${FULL_PERCONA_VERSION}         percona-server-devel-${FULL_PERCONA_VERSION}         percona-server-rocksdb-${FULL_PERCONA_VERSION}         percona-icu-data-files-${FULL_PERCONA_VERSION}         percona-mysql-shell-${FULL_MYSQL_SHELL_VERSION};     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /var/lib/mysql # buildkit
# Tue, 01 Dec 2026 18:37:08 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     /usr/bin/install -m 0775 -o mysql -g root -d /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d; 	find /etc/my.cnf /etc/my.cnf.d -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user)/#&/'; 	echo '!includedir /etc/my.cnf.d' >> /etc/my.cnf; 	printf '[mysqld]\nhost_cache_size=0\nskip-name-resolve\n' > /etc/my.cnf.d/docker.cnf; 	/usr/bin/install -m 0664 -o mysql -g root /dev/null /etc/sysconfig/mysql; 	echo "LD_PRELOAD=/usr/lib64/libjemalloc.so.1" >> /etc/sysconfig/mysql; 	echo "THP_SETTING=never" >> /etc/sysconfig/mysql; 	chown -R mysql:root /etc/my.cnf /etc/my.cnf.d; 	chmod -R ug+rwX /etc/my.cnf /etc/my.cnf.d # buildkit
# Tue, 01 Dec 2026 18:37:08 GMT
VOLUME [/var/lib/mysql /var/log/mysql]
# Tue, 01 Dec 2026 18:37:09 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/Percona-Lab/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown mysql:mysql /usr/local/percona # buildkit
# Tue, 01 Dec 2026 18:37:09 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Tue, 01 Dec 2026 18:37:09 GMT
COPY ps-entry-dockerhub.sh /docker-entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:37:09 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:37:09 GMT
USER mysql
# Tue, 01 Dec 2026 18:37:09 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 01 Dec 2026 18:37:09 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:dc92b036cab8c9cda4566b937a2694e252ce35457eccaed354d329dfcf36c4ec`  
		Last Modified: Tue, 01 Dec 2026 06:14:45 GMT  
		Size: 40.7 MB (40664923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c01eed3d78618e9e39bb9b8e55ac823a2f1c8531374c16ebddaadd01baa37183`  
		Last Modified: Tue, 01 Dec 2026 18:37:46 GMT  
		Size: 1.4 KB (1373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c08bc09290a406085756545f85b3fd7dfc8410287cb374e0085d6a6dd3eef7a`  
		Last Modified: Tue, 01 Dec 2026 18:37:46 GMT  
		Size: 9.6 MB (9558969 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:000d8e27d6b8be95932fb9e59707b8293031a56070685ca0e7975ba30f1812b4`  
		Last Modified: Tue, 01 Dec 2026 18:37:53 GMT  
		Size: 361.6 MB (361575820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4df13b9c65620be97fa409d8a89f40809d08fedaa189fb4d6b8c19a1e12ff659`  
		Last Modified: Tue, 01 Dec 2026 18:37:46 GMT  
		Size: 1.1 KB (1120 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:716b19040e7c45f1fa9952e8aafe0cc0438f8c84b4f211d0d2154643e7cc770d`  
		Last Modified: Tue, 01 Dec 2026 18:37:47 GMT  
		Size: 4.0 KB (3958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebb6c12a44805bdc7078c0e977dc6f1687861f9c730e65d6fd02e41acb28fb32`  
		Last Modified: Tue, 01 Dec 2026 18:37:47 GMT  
		Size: 3.3 KB (3282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:ps-8.0.46-37` - unknown; unknown

```console
$ docker pull percona@sha256:5d9860efe72a0eb27136b94d1e6ecfad2ec0f37f0506bfeb6fda93af1cc3ddb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 KB (30847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d05ebaf7511ea0e35101b019271aeaf2aace448f869fa4d9d022e9f8a4f093f7`

```dockerfile
```

-	Layers:
	-	`sha256:901b01f1764a50c369a36dccf45c58e2074a263f8ca886e871fa6a4a2084c4d7`  
		Last Modified: Tue, 01 Dec 2026 18:37:46 GMT  
		Size: 30.8 KB (30847 bytes)  
		MIME: application/vnd.in-toto+json
