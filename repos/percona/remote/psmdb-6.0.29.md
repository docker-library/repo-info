## `percona:psmdb-6.0.29`

```console
$ docker pull percona@sha256:8a2370614d83a5fda9f0fe521ddfee437beb448f13ae9d464bd3a4359a7d0301
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-6.0.29` - linux; amd64

```console
$ docker pull percona@sha256:fea7400b8fb708657a4a30dff3f182175767dcfc9ebebd94549e332e94943e86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.9 MB (280868682 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:310ee120b8f047a3f6618cf5a34f8b180247e64257f88057b91e9bdc04059772`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

```dockerfile
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:34:34 GMT
ENV container oci
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:cefea1640d0cd83c49def4d0e273690664ab18d6cc555c6b6ac5c59329f13d3e in /      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:34:35 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:34:36 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:34:11Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:34:11Z" "architecture"="x86_64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:34:11Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:55:17 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Wed, 02 Dec 2026 19:55:17 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 3E6D826D3FBAB389C2F38E34BC4D06A08D8B756F;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     gpg --batch --export --armor 3E6D826D3FBAB389C2F38E34BC4D06A08D8B756F > ${GNUPGHOME}/RPM-GPG-KEY-oracle;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9 ${GNUPGHOME}/RPM-GPG-KEY-oracle;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Wed, 02 Dec 2026 19:55:17 GMT
ENV PSMDB_VERSION=6.0.29-23
# Wed, 02 Dec 2026 19:55:17 GMT
ENV OS_VER=el9
# Wed, 02 Dec 2026 19:55:17 GMT
ENV FULL_PERCONA_VERSION=6.0.29-23.el9
# Wed, 02 Dec 2026 19:55:17 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Wed, 02 Dec 2026 19:55:17 GMT
ENV PSMDB_REPO=release
# Wed, 02 Dec 2026 19:55:17 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Wed, 02 Dec 2026 19:55:17 GMT
ENV CALL_HOME_VERSION=0.1
# Wed, 02 Dec 2026 19:55:17 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Wed, 02 Dec 2026 19:55:37 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-60 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_PERCONA_VERSION}         percona-mongodb-mongosh         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         libcap         krb5-libs         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-60/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Wed, 02 Dec 2026 19:55:37 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Wed, 02 Dec 2026 19:55:37 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Wed, 02 Dec 2026 19:55:37 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Wed, 02 Dec 2026 19:55:37 GMT
ENV GOSU_VERSION=1.11
# Wed, 02 Dec 2026 19:55:39 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Wed, 02 Dec 2026 19:55:39 GMT
VOLUME [/data/db]
# Wed, 02 Dec 2026 19:55:39 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Wed, 02 Dec 2026 19:55:39 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Wed, 02 Dec 2026 19:55:39 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Wed, 02 Dec 2026 19:55:39 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:55:39 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 02 Dec 2026 19:55:39 GMT
EXPOSE map[27017/tcp:{}]
# Wed, 02 Dec 2026 19:55:39 GMT
USER 1001
# Wed, 02 Dec 2026 19:55:39 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd9d4f7894e31dd6474741b40cd339b2f4baa2926e326339f93e1a29e6a84d54`  
		Last Modified: Wed, 02 Dec 2026 19:56:06 GMT  
		Size: 9.3 MB (9283804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a53ff3f9425b32b413785b3e4bef1b6eec015a11b58e95e56e980a65a4dfd7f5`  
		Last Modified: Wed, 02 Dec 2026 19:56:11 GMT  
		Size: 230.0 MB (229970107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:baec925f2ece4de3d78ab81026a5af3555d48683fcb4d3973c2b3219ada41e6c`  
		Last Modified: Wed, 02 Dec 2026 19:56:05 GMT  
		Size: 1.7 KB (1675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6240b8c118ae32061e789de09215710208d79793d8f9ee126381f01f3cbf858c`  
		Last Modified: Wed, 02 Dec 2026 19:56:07 GMT  
		Size: 4.1 KB (4072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59f2c17acdb5e413d3cef968a556ed40579c21edff495631126e096b5c2da142`  
		Last Modified: Wed, 02 Dec 2026 19:56:08 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ee22a65a82ef9be825596bb2988f584bcb747a2737701ea34b79935a2d59f1`  
		Last Modified: Wed, 02 Dec 2026 19:56:08 GMT  
		Size: 914.5 KB (914519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c206bbbf1b787cf0121221d0593c3ce832a461943d3bb28325a8fa85c33e9e2`  
		Last Modified: Wed, 02 Dec 2026 19:56:08 GMT  
		Size: 13.2 KB (13205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba960a3437873f49f70c1af9506919930ab89fcc1004f5d03a2b01aa576f551`  
		Last Modified: Wed, 02 Dec 2026 19:56:09 GMT  
		Size: 4.0 KB (3960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:056a72eec0ae3d7abe78f879f70696b1a1a4b470b09707f3c47e56c6ee1254c2`  
		Last Modified: Wed, 02 Dec 2026 19:56:09 GMT  
		Size: 5.0 KB (4968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-6.0.29` - unknown; unknown

```console
$ docker pull percona@sha256:c55e0dcccc8c8fba5c1bdd00dfe24e33b2d5129140ff73610e069cb7cd65dc64
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.9 KB (32938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1e145e9cc4ddf9634366bf9cdab6b5892a4659ce2df83fb76a6115f80ffb385`

```dockerfile
```

-	Layers:
	-	`sha256:e094c2cdae3bd847c236b123c99d14caee89eff585f11e03900f4c70114a5ccc`  
		Last Modified: Wed, 02 Dec 2026 19:56:05 GMT  
		Size: 32.9 KB (32938 bytes)  
		MIME: application/vnd.in-toto+json
