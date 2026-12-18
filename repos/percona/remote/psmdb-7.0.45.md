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
