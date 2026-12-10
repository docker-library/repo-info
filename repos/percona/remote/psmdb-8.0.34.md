## `percona:psmdb-8.0.34`

```console
$ docker pull percona@sha256:797a0d7d432281584c725c3c32ccbdc35fc77b71201ed4581080fad98edd1c77
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-8.0.34` - linux; amd64

```console
$ docker pull percona@sha256:405167d12a8ca3103f10429d4c3efbf090739957e9833aff704d62200b1b6863
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.7 MB (325711053 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4cfb769aef931dfd5c407d96ddc3331f8ab42142de072415b1f125d04a3927a7`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Thu, 10 Dec 2026 00:25:05 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Thu, 10 Dec 2026 00:25:05 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Thu, 10 Dec 2026 00:25:05 GMT
ENV PSMDB_VERSION=8.0.34-15
# Thu, 10 Dec 2026 00:25:05 GMT
ENV OS_VER=el9
# Thu, 10 Dec 2026 00:25:05 GMT
ENV FULL_PERCONA_VERSION=8.0.34-15.el9
# Thu, 10 Dec 2026 00:25:05 GMT
ENV MONGO_TOOLS_VERSION=100.19.1-2
# Thu, 10 Dec 2026 00:25:05 GMT
ENV FULL_MONGO_TOOLS_VERSION=100.19.1-2.el9
# Thu, 10 Dec 2026 00:25:05 GMT
ENV MONGOSH_VERSION=2.13.0-1
# Thu, 10 Dec 2026 00:25:05 GMT
ENV FULL_MONGOSH_VERSION=2.13.0-1.el9
# Thu, 10 Dec 2026 00:25:05 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Thu, 10 Dec 2026 00:25:05 GMT
ENV PSMDB_REPO=release
# Thu, 10 Dec 2026 00:25:05 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Thu, 10 Dec 2026 00:25:05 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Thu, 10 Dec 2026 00:25:05 GMT
ENV CALL_HOME_VERSION=0.1
# Thu, 10 Dec 2026 00:25:05 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Thu, 10 Dec 2026 00:25:29 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-80 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_MONGO_TOOLS_VERSION}         percona-mongodb-mongosh-${FULL_MONGOSH_VERSION}         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         krb5-libs         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-80/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Thu, 10 Dec 2026 00:25:30 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Thu, 10 Dec 2026 00:25:30 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Thu, 10 Dec 2026 00:25:30 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Thu, 10 Dec 2026 00:25:30 GMT
ENV GOSU_VERSION=1.11
# Thu, 10 Dec 2026 00:25:31 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Thu, 10 Dec 2026 00:25:31 GMT
VOLUME [/data/db]
# Thu, 10 Dec 2026 00:25:31 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Thu, 10 Dec 2026 00:25:32 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Thu, 10 Dec 2026 00:25:32 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Thu, 10 Dec 2026 00:25:32 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:25:32 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 00:25:32 GMT
EXPOSE map[27017/tcp:{}]
# Thu, 10 Dec 2026 00:25:32 GMT
USER 1001
# Thu, 10 Dec 2026 00:25:32 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:ebee5880e3eb43ee6b4a396e31b35497ee9a5c1e459700e364367e59580cc002`  
		Last Modified: Tue, 08 Dec 2026 19:57:07 GMT  
		Size: 40.6 MB (40649531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be0a4ee474bdb12479644f4f5e4f7b7e890a74539bc29907fdea98c99607e5a7`  
		Last Modified: Thu, 10 Dec 2026 00:26:03 GMT  
		Size: 9.2 MB (9244488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df2924b11266a23e049e6e8a437f4f988f74131d40234dcaeb6c756dd4244166`  
		Last Modified: Thu, 10 Dec 2026 00:26:08 GMT  
		Size: 274.9 MB (274864062 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1e58b33ecf35f89ad42c0416dc72ff92bc1861cec7afdfeded4c0884276947d`  
		Last Modified: Thu, 10 Dec 2026 00:26:02 GMT  
		Size: 1.7 KB (1677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de4a7bb27afdda2bbe4ef17f7e2ea222b19dc1e887f4a00a787e8ea05bd322a5`  
		Last Modified: Thu, 10 Dec 2026 00:26:02 GMT  
		Size: 4.1 KB (4072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb44f70a4ef4d794496e85e97fdd96204c9614873ac6d28fe4763855bd335be6`  
		Last Modified: Thu, 10 Dec 2026 00:26:04 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c67440a0854a6f4f6e691ef7c13a608046127236f542c2085ec38638dab90637`  
		Last Modified: Thu, 10 Dec 2026 00:26:04 GMT  
		Size: 914.5 KB (914517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4edb8b9934fcc338eb64bedc3b3ae57d25c038eecfb5837fe5836f00fdac22c`  
		Last Modified: Thu, 10 Dec 2026 00:26:04 GMT  
		Size: 13.2 KB (13205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cecea13d2315a21db5fd1a001ef9b4242bc02c030ccbc8090b593e34e1412194`  
		Last Modified: Thu, 10 Dec 2026 00:26:05 GMT  
		Size: 4.0 KB (3959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1976aa34577e960c0df2dbe41867fc9f1c4f132d540de59198842559ec3b0b4`  
		Last Modified: Thu, 10 Dec 2026 00:26:05 GMT  
		Size: 5.0 KB (4965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-8.0.34` - unknown; unknown

```console
$ docker pull percona@sha256:3a1e94c2a75df98107b6ad8b7735720e1982d948823ea0f12046789defcf7b18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 KB (33869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32547951c3eb1675aec225aef610b635462122f68e5b22ba8de3b74c4611bee5`

```dockerfile
```

-	Layers:
	-	`sha256:aaa24d8e0b12a5c2fc58c00303a9e437558ead2ef8159f90a46084d5ca431f9a`  
		Last Modified: Thu, 10 Dec 2026 00:26:02 GMT  
		Size: 33.9 KB (33869 bytes)  
		MIME: application/vnd.in-toto+json
