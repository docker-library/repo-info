## `percona:psmdb-7.0.45`

```console
$ docker pull percona@sha256:967145319515c272914ed1fec8e13578152bc86963052170c9b435d3baf25402
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `percona:psmdb-7.0.45` - linux; amd64

```console
$ docker pull percona@sha256:a6f31479abd79beafe0c079176a50add530fdd4690dc47293ce671e1b1ef5ed1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **305.3 MB (305314168 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f110ca16d366e498e61d3280acb3f62e020e6f3611c96ac1e345600cee881c8`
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
# Mon, 28 Dec 2026 21:49:02 GMT
LABEL org.opencontainers.image.authors=info@percona.com
# Mon, 28 Dec 2026 21:49:02 GMT
RUN set -ex;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4D1BB29D63D98E422B2113B19334A25F8507EFA5 99DB70FAE1D7CE227FB6488205B555B38483C65D 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1;     gpg --batch --export --armor 4D1BB29D63D98E422B2113B19334A25F8507EFA5 > ${GNUPGHOME}/PERCONA-PACKAGING-KEY;     gpg --batch --export --armor 99DB70FAE1D7CE227FB6488205B555B38483C65D > ${GNUPGHOME}/RPM-GPG-KEY-centosofficial;     gpg --batch --export --armor 94E279EB8D8F25B21810ADF121EA45AB2F86D6A1 > ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     rpmkeys --import ${GNUPGHOME}/PERCONA-PACKAGING-KEY ${GNUPGHOME}/RPM-GPG-KEY-centosofficial ${GNUPGHOME}/RPM-GPG-KEY-EPEL-9;     curl -Lf -o /tmp/percona-release.rpm https://repo.percona.com/yum/percona-release-latest.noarch.rpm;     rpmkeys --checksig /tmp/percona-release.rpm;     microdnf install -y findutils;     rpm -i /tmp/percona-release.rpm;     rm -rf "$GNUPGHOME" /tmp/percona-release.rpm;     rpm --import /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY # buildkit
# Mon, 28 Dec 2026 21:49:02 GMT
ENV PSMDB_VERSION=7.0.45-24
# Mon, 28 Dec 2026 21:49:02 GMT
ENV OS_VER=el9
# Mon, 28 Dec 2026 21:49:02 GMT
ENV FULL_PERCONA_VERSION=7.0.45-24.el9
# Mon, 28 Dec 2026 21:49:02 GMT
ENV MONGO_TOOLS_VERSION=100.19.1-2
# Mon, 28 Dec 2026 21:49:02 GMT
ENV FULL_MONGO_TOOLS_VERSION=100.19.1-2.el9
# Mon, 28 Dec 2026 21:49:02 GMT
ENV MONGOSH_VERSION=2.13.0-1
# Mon, 28 Dec 2026 21:49:02 GMT
ENV FULL_MONGOSH_VERSION=2.13.0-1.el9
# Mon, 28 Dec 2026 21:49:02 GMT
ENV K8S_TOOLS_VERSION=0.5.0
# Mon, 28 Dec 2026 21:49:02 GMT
ENV PSMDB_REPO=release
# Mon, 28 Dec 2026 21:49:02 GMT
ENV CALL_HOME_DOWNLOAD_SHA256=5e84d2f1a5d57f44c46e6a1f16794d649d3de09fe8021f0294bc321c89e51068
# Mon, 28 Dec 2026 21:49:02 GMT
ENV CALL_HOME_VERSION=0.1
# Mon, 28 Dec 2026 21:49:02 GMT
ARG PERCONA_TELEMETRY_DISABLE=1
# Mon, 28 Dec 2026 21:49:23 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     percona-release enable psmdb-70 ${PSMDB_REPO};     microdnf -y update libgcrypt;     microdnf -y install         percona-server-mongodb-mongos-${FULL_PERCONA_VERSION}         percona-server-mongodb-tools-${FULL_MONGO_TOOLS_VERSION}         percona-mongodb-mongosh-${FULL_MONGOSH_VERSION}         numactl         numactl-libs         procps-ng         jq         tar         oniguruma         cyrus-sasl-gssapi         cyrus-sasl-plain         krb5-libs         curl-minimal         policycoreutils;             curl -Lf -o /tmp/Percona-Server-MongoDB-server.rpm http://repo.percona.com/psmdb-70/yum/${PSMDB_REPO}/9/RPMS/x86_64/percona-server-mongodb-server-${FULL_PERCONA_VERSION}.x86_64.rpm;     rpmkeys --checksig /tmp/Percona-Server-MongoDB-server.rpm;     rpm -iv /tmp/Percona-Server-MongoDB-server.rpm --nodeps;     rm -rf /tmp/Percona-Server-MongoDB-server.rpm;     microdnf clean all;     rm -rf /var/cache/dnf /var/cache/yum /data/db && mkdir -p /data/db;     chown -R 1001:0 /data/db # buildkit
# Mon, 28 Dec 2026 21:49:23 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN useradd -u 1001 -r -g 0 -m -s /sbin/nologin             -c "Default Application User" mongodb;     chmod g+rwx /var/log/mongo;     chown :0 /var/log/mongo # buildkit
# Mon, 28 Dec 2026 21:49:23 GMT
COPY LICENSE /licenses/LICENSE.Dockerfile # buildkit
# Mon, 28 Dec 2026 21:49:23 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN cp /usr/share/doc/percona-server-mongodb-server/LICENSE-Community.txt /licenses/LICENSE.Percona-Server-for-MongoDB # buildkit
# Mon, 28 Dec 2026 21:49:23 GMT
ENV GOSU_VERSION=1.11
# Mon, 28 Dec 2026 21:49:25 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -Lf -o /usr/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64;     curl -Lf -o /usr/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-amd64.asc;         export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify /usr/bin/gosu.asc /usr/bin/gosu;     rm -rf "$GNUPGHOME" /usr/bin/gosu.asc;         chmod +x /usr/bin/gosu;     curl -f -o /licenses/LICENSE.gosu https://raw.githubusercontent.com/tianon/gosu/${GOSU_VERSION}/LICENSE # buildkit
# Mon, 28 Dec 2026 21:49:25 GMT
VOLUME [/data/db]
# Mon, 28 Dec 2026 21:49:25 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -ex;     curl -fSL https://cdnjs.cloudflare.com/ajax/libs/js-yaml/4.1.0/js-yaml.min.js -o /js-yaml.js;     echo "45dc3dd03dc07a06705a2c2989b8c7f709013f04bd5386e3279d4e447f07ebd7  /js-yaml.js" | sha256sum -c - # buildkit
# Mon, 28 Dec 2026 21:49:26 GMT
# ARGS: PERCONA_TELEMETRY_DISABLE=1
RUN set -eux;     curl -fL "https://github.com/percona/telemetry-agent/archive/refs/tags/phase-$CALL_HOME_VERSION.tar.gz" -o "phase-$CALL_HOME_VERSION.tar.gz";     echo "$CALL_HOME_DOWNLOAD_SHA256 phase-$CALL_HOME_VERSION.tar.gz" | sha256sum --strict --check;     tar -xvf phase-$CALL_HOME_VERSION.tar.gz;     cp telemetry-agent-phase-$CALL_HOME_VERSION/call-home.sh .;    rm -rf telemetry-agent-phase-$CALL_HOME_VERSION phase-$CALL_HOME_VERSION.tar.gz;     chmod a+rx /call-home.sh;     mkdir -p /usr/local/percona;     chown 1001:1001 /usr/local/percona # buildkit
# Mon, 28 Dec 2026 21:49:26 GMT
ENV CALL_HOME_OPTIONAL_PARAMS= -s el9
# Mon, 28 Dec 2026 21:49:26 GMT
COPY ps-entry-dockerhub.sh /entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:49:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 28 Dec 2026 21:49:26 GMT
EXPOSE map[27017/tcp:{}]
# Mon, 28 Dec 2026 21:49:26 GMT
USER 1001
# Mon, 28 Dec 2026 21:49:26 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b37c1e3f3e58cc0affea113428908734ee4017472714874fe78af067c84ab9f0`  
		Last Modified: Mon, 28 Dec 2026 21:49:53 GMT  
		Size: 9.2 MB (9239008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74232d045c8682a06df26cc79617bb70407e5e9ee1596f442c174b0cb9be44af`  
		Last Modified: Mon, 28 Dec 2026 21:49:57 GMT  
		Size: 254.5 MB (254472641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6a909a20161ea4ed9da64034b141ae3440f77653b62c4ea785d6c620fb2ac4c`  
		Last Modified: Mon, 28 Dec 2026 21:49:52 GMT  
		Size: 1.7 KB (1677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b83782b3e9eec1a00ee9d70d07cf8b93e3948dba4c3c1032f2b3a47cb46d21e`  
		Last Modified: Mon, 28 Dec 2026 21:49:52 GMT  
		Size: 4.1 KB (4074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b32021aad462e68b734e2f3e0bf67cde1bb06925e89a3a9818591cb9b084ef42`  
		Last Modified: Mon, 28 Dec 2026 21:49:54 GMT  
		Size: 10.6 KB (10574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d23e3680354fc7b308069c445216368f3cf99301b9f6b90220642e1e75fad7cf`  
		Last Modified: Mon, 28 Dec 2026 21:49:54 GMT  
		Size: 914.5 KB (914517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41900ec8805f1eb2b44943a570ed7e107c5ec7853f90de207aaa1fce60787cff`  
		Last Modified: Mon, 28 Dec 2026 21:49:54 GMT  
		Size: 13.2 KB (13205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:239584d7811905f113478d9d7c712f9fe9a811a63cbf6f2909f570c9bf61fedf`  
		Last Modified: Mon, 28 Dec 2026 21:49:55 GMT  
		Size: 4.0 KB (3960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:917f77bfd60db59b437033a342b44fec8316b643ca72d95a32a35de2e85b8135`  
		Last Modified: Mon, 28 Dec 2026 21:49:55 GMT  
		Size: 5.0 KB (4970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `percona:psmdb-7.0.45` - unknown; unknown

```console
$ docker pull percona@sha256:fafc395d1e059c9c3a558651dda5eb6c77d50da7d8c2cb6713fb0f210adf0cce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.7 KB (33662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e64c8ce21365fe2687a5a5adea13303d4380744afef68195dc4bc61debf9de2`

```dockerfile
```

-	Layers:
	-	`sha256:0eb7d6426911ca225c20796174bf40ec9edd28627a94d1fdc3d29adc001e3179`  
		Last Modified: Mon, 28 Dec 2026 21:49:52 GMT  
		Size: 33.7 KB (33662 bytes)  
		MIME: application/vnd.in-toto+json
