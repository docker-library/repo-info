## `percona:psmdb-8.0.34`

```console
$ docker pull percona@sha256:6e815e57803353d9182f11e47d5373c8c23c5925a5e8480b550673092cf30bea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-8.0.34` - linux; amd64

```console
$ docker pull percona@sha256:bcea99147fe52ca5203e8949d56d8b4d0f80ca1a0eb12c7e179002673fa68891
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.7 MB (325718461 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36c1f54029187ecc10c46f0caca40c6309415ed78927f56900275a497b7d7844`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Fri, 11 Dec 2026 00:28:33 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Fri, 11 Dec 2026 00:28:33 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Fri, 11 Dec 2026 00:28:33 GMT
ENV PSMDB_VERSION=8.0.34-15
# Fri, 11 Dec 2026 00:28:33 GMT
ENV OS_VER=el9
# Fri, 11 Dec 2026 00:28:33 GMT
ENV FULL_PERCONA_VERSION=8.0.34-15.el9
# Fri, 11 Dec 2026 00:28:33 GMT
ENV MONGO_TOOLS_VERSION=100.19.1-2
# Fri, 11 Dec 2026 00:28:33 GMT
ENV FULL_MONGO_TOOLS_VERSION=100.19.1-2.el9
# Fri, 11 Dec 2026 00:28:33 GMT
ENV MONGOSH_VERSION=2.13.0-1
# Fri, 11 Dec 2026 00:28:33 GMT
ENV FULL_MONGOSH_VERSION=2.13.0-1.el9
# Fri, 11 Dec 2026 00:28:33 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Fri, 11 Dec 2026 00:28:33 GMT
ENV PSMDB_REPO=release
# Fri, 11 Dec 2026 00:28:33 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Fri, 11 Dec 2026 00:28:33 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Fri, 11 Dec 2026 00:28:33 GMT
ENV CALL_HOME_VERSION=0.1
# Fri, 11 Dec 2026 00:28:33 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Fri, 11 Dec 2026 00:28:56 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-80 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_MONGO_TOOLS_VERSION}         percona-mongodb-mongosh-${FULL_MONGOSH_VERSION}         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         krb5-libs         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-80/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Fri, 11 Dec 2026 00:28:56 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Fri, 11 Dec 2026 00:28:56 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Fri, 11 Dec 2026 00:28:56 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Fri, 11 Dec 2026 00:28:56 GMT
ENV GOSU_VERSION=1.11
# Fri, 11 Dec 2026 00:28:58 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Fri, 11 Dec 2026 00:28:58 GMT
VOLUME [/data/db]
# Fri, 11 Dec 2026 00:28:59 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Fri, 11 Dec 2026 00:28:59 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Fri, 11 Dec 2026 00:28:59 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Fri, 11 Dec 2026 00:28:59 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:59 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 11 Dec 2026 00:28:59 GMT
EXPOSE map[27017/tcp:{}]
# Fri, 11 Dec 2026 00:28:59 GMT
USER 1001
# Fri, 11 Dec 2026 00:28:59 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79b2a93aa4dd8205e7ee58d56dc2942b38f33f965124b7e8ddc8a7597a5343e6`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 9.3 MB (9266047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8859453b9c30bca5207547e0f7912ded11590a892799f43176101bb933f05058`  
		Last Modified: Fri, 11 Dec 2026 00:29:35 GMT  
		Size: 274.9 MB (274866017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b023765c55f92ca3132d3cc9d62b757a0ca82921af8e2f258ed4bda3a5eb7bbc`  
		Last Modified: Fri, 11 Dec 2026 00:29:29 GMT  
		Size: 1.7 KB (1673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb0e229e10719ec3908e903ce26e5865f069f57b3abc3e77c6d59a6118c91940`  
		Last Modified: Fri, 11 Dec 2026 00:29:29 GMT  
		Size: 4.1 KB (4073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4684468c34b5a80366c311172105b44c36b74553ec94965c172ac062c288005e`  
		Last Modified: Fri, 11 Dec 2026 00:29:31 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b07cb7f9ba18b3b8800605a76be2c5a6dd767afa68aa9986b4d83526b0445467`  
		Last Modified: Fri, 11 Dec 2026 00:29:31 GMT  
		Size: 914.5 KB (914516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17c6fee416199a33d5b2121c322411f64a10bf35dd60c518772d062db61aae1f`  
		Last Modified: Fri, 11 Dec 2026 00:29:31 GMT  
		Size: 13.2 KB (13205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d9df86e6c7d7bae66407bce38f86034f7e8fdbc8bfc57d0ecc65e5b18440759`  
		Last Modified: Fri, 11 Dec 2026 00:29:32 GMT  
		Size: 4.0 KB (3957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:566486400059f2c1819f6f0e1038f264b81d1ceb1c3064edfab8bcead7912d59`  
		Last Modified: Fri, 11 Dec 2026 00:29:32 GMT  
		Size: 5.0 KB (4966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-8.0.34` - unknown; unknown

```console
$ docker pull percona@sha256:eb19f0abcb8a95b0c06fd8a04e6010f2350eba493ddeb72a69c1ff53e9af54db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 KB (33869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66287dd905c9caaa12e0b9a3a7f80f29c59c56f1e99b586bcdee046abe4018da`

```dockerfile
```

-	Layers:
	-	`sha256:ee9c6e85e6c615cf5836daea7dc8d281e4344a2ce08f97ba71ad58806c338407`  
		Last Modified: Fri, 11 Dec 2026 00:29:29 GMT  
		Size: 33.9 KB (33869 bytes)  
		MIME: application/vnd.in-toto+json
