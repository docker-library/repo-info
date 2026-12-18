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
