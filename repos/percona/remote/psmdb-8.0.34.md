## `percona:psmdb-8.0.34`

```console
$ docker pull percona@sha256:def1a95f618793e5001d768d36d2475e52dd8c727135fc917c3a88422138329d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-8.0.34` - linux; amd64

```console
$ docker pull percona@sha256:be6e6560ac1a67fdcf8540e93674f7a372f4dde80f52b4d4bc1b6df552e523e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.7 MB (325722397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df5059c9eb8a81d2196018fb2ef2c6044b00393b877fd86fa4a562b0111ec7fa`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["mongod"]`

```dockerfile
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:31:18 GMT
ENV container oci
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:29db2d2b79cfd6de3042c74ec749d5593d91365014a0536c93a5da8f78bce4a2 in /      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:31:19 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:31:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:30:59Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:30:59Z" "architecture"="x86_64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:30:59Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:48:58 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Mon, 28 Dec 2026 21:48:58 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Mon, 28 Dec 2026 21:48:58 GMT
ENV PSMDB_VERSION=8.0.34-15
# Mon, 28 Dec 2026 21:48:58 GMT
ENV OS_VER=el9
# Mon, 28 Dec 2026 21:48:58 GMT
ENV FULL_PERCONA_VERSION=8.0.34-15.el9
# Mon, 28 Dec 2026 21:48:58 GMT
ENV MONGO_TOOLS_VERSION=100.19.1-2
# Mon, 28 Dec 2026 21:48:58 GMT
ENV FULL_MONGO_TOOLS_VERSION=100.19.1-2.el9
# Mon, 28 Dec 2026 21:48:58 GMT
ENV MONGOSH_VERSION=2.13.0-1
# Mon, 28 Dec 2026 21:48:58 GMT
ENV FULL_MONGOSH_VERSION=2.13.0-1.el9
# Mon, 28 Dec 2026 21:48:58 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Mon, 28 Dec 2026 21:48:58 GMT
ENV PSMDB_REPO=release
# Mon, 28 Dec 2026 21:48:58 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Mon, 28 Dec 2026 21:48:58 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Mon, 28 Dec 2026 21:48:58 GMT
ENV CALL_HOME_VERSION=0.1
# Mon, 28 Dec 2026 21:48:58 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Mon, 28 Dec 2026 21:49:19 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-80 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_MONGO_TOOLS_VERSION}         percona-mongodb-mongosh-${FULL_MONGOSH_VERSION}         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         krb5-libs         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-80/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Mon, 28 Dec 2026 21:49:19 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Mon, 28 Dec 2026 21:49:19 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Mon, 28 Dec 2026 21:49:19 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Mon, 28 Dec 2026 21:49:19 GMT
ENV GOSU_VERSION=1.11
# Mon, 28 Dec 2026 21:49:21 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Mon, 28 Dec 2026 21:49:21 GMT
VOLUME [/data/db]
# Mon, 28 Dec 2026 21:49:21 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Mon, 28 Dec 2026 21:49:22 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Mon, 28 Dec 2026 21:49:22 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Mon, 28 Dec 2026 21:49:22 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:49:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 28 Dec 2026 21:49:22 GMT
EXPOSE map[27017/tcp:{}]
# Mon, 28 Dec 2026 21:49:22 GMT
USER 1001
# Mon, 28 Dec 2026 21:49:22 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c179d4b0c1f4b1e870162b188a173cae0f1862e18b53d3c8ef32009f0302c85d`  
		Last Modified: Mon, 28 Dec 2026 21:49:52 GMT  
		Size: 9.2 MB (9239018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f001345736a16a5c1ffb199a459769e1d7bc6f7ea401d29dcf9b2389377d3c8`  
		Last Modified: Mon, 28 Dec 2026 21:49:57 GMT  
		Size: 274.9 MB (274880861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f337d7129abea0effcc7db762e8ba781903e6bd5d155fb840bf453a9cf6babf2`  
		Last Modified: Mon, 28 Dec 2026 21:49:52 GMT  
		Size: 1.7 KB (1675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57df7bc726ce5633bb68cf0ea454a357c6b9de6d059ca32695cfcb2aa7a5ba95`  
		Last Modified: Mon, 28 Dec 2026 21:49:52 GMT  
		Size: 4.1 KB (4073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2042fb7097efaecb5c188e8195b9d528c8936d3d9ec0dd8a280bc91ab027128e`  
		Last Modified: Mon, 28 Dec 2026 21:49:53 GMT  
		Size: 10.6 KB (10578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b381f529823a69cacdd31d04b04a2a5d1f7d1afbb61bfcf64dae57e0977ec668`  
		Last Modified: Mon, 28 Dec 2026 21:49:53 GMT  
		Size: 914.5 KB (914520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f180f4045c22336ab4facc44dfe2a7ea776bd1f367497b6917a733a904196c75`  
		Last Modified: Mon, 28 Dec 2026 21:49:54 GMT  
		Size: 13.2 KB (13205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df1928fd86886d3827a9d14a94095390eef9e274cbe6e12882ea2296a933bbd0`  
		Last Modified: Mon, 28 Dec 2026 21:49:55 GMT  
		Size: 4.0 KB (3959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4479cf014d7ca44a3ddf30e1d947cf14d92f5756d5ded52601a744e9419707bf`  
		Last Modified: Mon, 28 Dec 2026 21:49:55 GMT  
		Size: 5.0 KB (4966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-8.0.34` - unknown; unknown

```console
$ docker pull percona@sha256:ef0578d10069f6794ca48af7b6211e4b318935eaa06145507b1e8111e95887be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 KB (33869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ae691029dd2243ee7c26ac7950d27188720502211879f39f45ae45f2c2e262a`

```dockerfile
```

-	Layers:
	-	`sha256:54ca469c805054be9ae1f14557561387d1c76317fab2070b9d9b767e477c2bb3`  
		Last Modified: Mon, 28 Dec 2026 21:49:52 GMT  
		Size: 33.9 KB (33869 bytes)  
		MIME: application/vnd.in-toto+json
