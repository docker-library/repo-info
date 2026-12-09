## `neo4j:5-enterprise-ubi10`

```console
$ docker pull neo4j@sha256:0640befff9e82ed89f2b5a5835d1044e259a186a1b52e700782b44c3c5970ec7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:5-enterprise-ubi10` - linux; amd64

```console
$ docker pull neo4j@sha256:548368cd2a64385402f19e8e3571f139b5198f0cd22729412b77a2cdbdd341e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **617.3 MB (617251242 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c31c7d0104cd21ea3a7b27f4b2f116e527b91880262a53848673e6b1dfb4250`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL io.openshift.expose-services=""
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 07 Dec 2026 09:23:06 GMT
ENV container oci
# Mon, 07 Dec 2026 09:23:07 GMT
COPY dir:4fe15ae6dfa9660cd921bb441c4d076bb4a7aa13538804fef91302c25a55f2ad in /      
# Mon, 07 Dec 2026 09:23:07 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 07 Dec 2026 09:23:07 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 09:23:07 GMT
COPY dir:00ff2da8f964f00e3ba4395a650591e504dbd006233de12012fb032d9602b680 in /usr/share/buildinfo/      
# Mon, 07 Dec 2026 09:23:07 GMT
COPY dir:00ff2da8f964f00e3ba4395a650591e504dbd006233de12012fb032d9602b680 in /root/buildinfo/      
# Mon, 07 Dec 2026 09:23:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-07T09:22:43Z" "org.opencontainers.image.revision"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "build-date"="2026-12-07T09:22:43Z" "architecture"="x86_64" "vcs-ref"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "vcs-type"="git" "release"="1796634896"org.opencontainers.image.created=2026-12-07T09:22:43Z,org.opencontainers.image.revision=c23aef049208caae8fdcbeb287ce13dd728d7f8c
# Tue, 08 Dec 2026 20:59:22 GMT
RUN set -eux;     arch="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${arch}" in         'x86_64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini";             tini_sha="93dcc18adc78c65a028a84799ecf8ad40c936fdfc5f2a57b1acda5a8117fa82c";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-x86_64";             suexec_sha="675e7b454ad96e7631029f0b71c9ad5a6c23b553a8952ed528de1e591ca7cef0";             ;;         'aarch64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini-arm64";             tini_sha="07952557df20bfd2a95f9bef198b445e006171969499a1d361bd9e6f8e5e0e81";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-arm64";             suexec_sha="a08773d4af76a30371f8d1c93e86e8ac2b0379c9e75dce9d694c5059b0544909";             ;;         *) echo >&2 "Neo4j does not currently have a docker image for architecture $arch"; exit 1 ;;     esac;     microdnf install -y --nodocs         findutils         gnupg         gzip         hostname         java-21-openjdk-headless         jq         procps         tar         wget         which;     wget -q ${tini_url} -O /usr/bin/tini;     wget -q ${tini_url}.asc -O tini.asc;     echo "${tini_sha}"  /usr/bin/tini | sha256sum -c --strict --quiet;     chmod a+x /usr/bin/tini;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys         595E85A6B1B4779EA4DAAEC70B588DFF0527A9B7         B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify tini.asc /usr/bin/tini;     wget -q ${suexec_url} -O /usr/bin/su-exec;     echo "${suexec_sha}" /usr/bin/su-exec | sha256sum -c;     chmod +x /usr/bin/su-exec;     gpgconf --kill all;     rm -rf "$GNUPGHOME" /tini.asc;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 20:59:22 GMT
ENV NEO4J_SHA256=737eb8926d4eb76cd3cebefa9a68a0a0ba02ef9709d5a0442779f5786b3576d9 NEO4J_TARBALL=neo4j-enterprise-5.26.35-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Tue, 08 Dec 2026 20:59:22 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.35-unix.tar.gz
# Tue, 08 Dec 2026 20:59:22 GMT
COPY ./local-package/* /startup/ # buildkit
# Tue, 08 Dec 2026 20:59:32 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.35-unix.tar.gz
RUN set -eux;     groupadd --gid 7474 --system neo4j && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j;     curl --fail --silent --show-error --location --remote-name ${NEO4J_URI};     echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet;     tar --extract --file ${NEO4J_TARBALL} --directory /var/lib;     mv /var/lib/neo4j-* "${NEO4J_HOME}";     rm ${NEO4J_TARBALL};     sed -i 's/Package Type:.*/Package Type: docker ubi10/' $NEO4J_HOME/packaging_info;     mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report;     mv "${NEO4J_HOME}"/data /data;     mv "${NEO4J_HOME}"/logs /logs;     chown -R neo4j:neo4j /data;     chmod -R 777 /data;     chown -R neo4j:neo4j /logs;     chmod -R 777 /logs;     chown -R neo4j:neo4j "${NEO4J_HOME}";     chmod -R 777 "${NEO4J_HOME}";     chmod -R 755 "${NEO4J_HOME}/bin";     ln -s /data "${NEO4J_HOME}"/data;     ln -s /logs "${NEO4J_HOME}"/logs # buildkit
# Tue, 08 Dec 2026 20:59:32 GMT
ENV PATH=/var/lib/neo4j/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 20:59:32 GMT
WORKDIR /var/lib/neo4j
# Tue, 08 Dec 2026 20:59:32 GMT
VOLUME [/data /logs]
# Tue, 08 Dec 2026 20:59:32 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Tue, 08 Dec 2026 20:59:32 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:59:32 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:5e2184c49fd11fb0f91bb1ec78f46ec00e714c3308a7bc1f9916aef807826e46`  
		Last Modified: Mon, 07 Dec 2026 10:20:05 GMT  
		Size: 35.0 MB (35000960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ae9f4aedb4499e64ea436526b99d90ec0f0b9863252c80a1557bead6f8d2c04`  
		Last Modified: Tue, 08 Dec 2026 21:00:00 GMT  
		Size: 86.5 MB (86496274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d04e6fec7469232e7705cfda2eebe0e48426304b5ed12b479e8b8d8efbdb49a`  
		Last Modified: Tue, 08 Dec 2026 20:59:57 GMT  
		Size: 10.1 KB (10077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75c8d0865d9668b65f325ed33b72b2c30d461b6299f2708adaa4ebf141daefd9`  
		Last Modified: Tue, 08 Dec 2026 21:00:10 GMT  
		Size: 495.7 MB (495743899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-enterprise-ubi10` - unknown; unknown

```console
$ docker pull neo4j@sha256:9dfb018cb0edf8b79e5dffa3772cf41d2e3467a63d5d80ef892a786156ad5137
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (1978497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:baf2900d1950a1735f7097e3f153af13dfcbdff939f8b5d572abd1b5e6f52b2c`

```dockerfile
```

-	Layers:
	-	`sha256:b9f5a1bdd9e9e52452b30fc999554c36503add0e03e56524036c5f8980b98a74`  
		Last Modified: Tue, 08 Dec 2026 20:59:57 GMT  
		Size: 2.0 MB (1958445 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:113d14506dee08fb34e0f4e3add6820dfedea6782fb2739c8c26f1dfe5bc1e0d`  
		Last Modified: Tue, 08 Dec 2026 20:59:57 GMT  
		Size: 20.1 KB (20052 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:5-enterprise-ubi10` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:52ffd0996310ee739cd9724a667c33a26d90db79b1034b65c3bff49cef076422
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **614.3 MB (614284549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26d4e5b94bbe7cd03dae008b4c5935edb5a8359c9b910a25ebb0e9b7815b9621`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL io.openshift.expose-services=""
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 07 Dec 2026 09:24:36 GMT
ENV container oci
# Mon, 07 Dec 2026 09:24:37 GMT
COPY dir:9544337f51e3df786759a51e2b3f100385732f6687c6309bc1c3b0180d4005e7 in /      
# Mon, 07 Dec 2026 09:24:38 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 07 Dec 2026 09:24:38 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 09:24:38 GMT
COPY dir:125fdaaef7da30d92da3909e87074c531e847c2dbc47ee7aaaef32262ecd5b56 in /usr/share/buildinfo/      
# Mon, 07 Dec 2026 09:24:39 GMT
COPY dir:125fdaaef7da30d92da3909e87074c531e847c2dbc47ee7aaaef32262ecd5b56 in /root/buildinfo/      
# Mon, 07 Dec 2026 09:24:39 GMT
LABEL "org.opencontainers.image.created"="2026-12-07T09:24:06Z" "org.opencontainers.image.revision"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "build-date"="2026-12-07T09:24:06Z" "architecture"="aarch64" "vcs-ref"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "vcs-type"="git" "release"="1796634896"org.opencontainers.image.created=2026-12-07T09:24:06Z,org.opencontainers.image.revision=c23aef049208caae8fdcbeb287ce13dd728d7f8c
# Tue, 08 Dec 2026 21:01:17 GMT
RUN set -eux;     arch="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${arch}" in         'x86_64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini";             tini_sha="93dcc18adc78c65a028a84799ecf8ad40c936fdfc5f2a57b1acda5a8117fa82c";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-x86_64";             suexec_sha="675e7b454ad96e7631029f0b71c9ad5a6c23b553a8952ed528de1e591ca7cef0";             ;;         'aarch64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini-arm64";             tini_sha="07952557df20bfd2a95f9bef198b445e006171969499a1d361bd9e6f8e5e0e81";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-arm64";             suexec_sha="a08773d4af76a30371f8d1c93e86e8ac2b0379c9e75dce9d694c5059b0544909";             ;;         *) echo >&2 "Neo4j does not currently have a docker image for architecture $arch"; exit 1 ;;     esac;     microdnf install -y --nodocs         findutils         gnupg         gzip         hostname         java-21-openjdk-headless         jq         procps         tar         wget         which;     wget -q ${tini_url} -O /usr/bin/tini;     wget -q ${tini_url}.asc -O tini.asc;     echo "${tini_sha}"  /usr/bin/tini | sha256sum -c --strict --quiet;     chmod a+x /usr/bin/tini;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys         595E85A6B1B4779EA4DAAEC70B588DFF0527A9B7         B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify tini.asc /usr/bin/tini;     wget -q ${suexec_url} -O /usr/bin/su-exec;     echo "${suexec_sha}" /usr/bin/su-exec | sha256sum -c;     chmod +x /usr/bin/su-exec;     gpgconf --kill all;     rm -rf "$GNUPGHOME" /tini.asc;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 21:01:17 GMT
ENV NEO4J_SHA256=737eb8926d4eb76cd3cebefa9a68a0a0ba02ef9709d5a0442779f5786b3576d9 NEO4J_TARBALL=neo4j-enterprise-5.26.35-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Tue, 08 Dec 2026 21:01:17 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.35-unix.tar.gz
# Tue, 08 Dec 2026 21:01:17 GMT
COPY ./local-package/* /startup/ # buildkit
# Tue, 08 Dec 2026 21:01:27 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.35-unix.tar.gz
RUN set -eux;     groupadd --gid 7474 --system neo4j && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j;     curl --fail --silent --show-error --location --remote-name ${NEO4J_URI};     echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet;     tar --extract --file ${NEO4J_TARBALL} --directory /var/lib;     mv /var/lib/neo4j-* "${NEO4J_HOME}";     rm ${NEO4J_TARBALL};     sed -i 's/Package Type:.*/Package Type: docker ubi10/' $NEO4J_HOME/packaging_info;     mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report;     mv "${NEO4J_HOME}"/data /data;     mv "${NEO4J_HOME}"/logs /logs;     chown -R neo4j:neo4j /data;     chmod -R 777 /data;     chown -R neo4j:neo4j /logs;     chmod -R 777 /logs;     chown -R neo4j:neo4j "${NEO4J_HOME}";     chmod -R 777 "${NEO4J_HOME}";     chmod -R 755 "${NEO4J_HOME}/bin";     ln -s /data "${NEO4J_HOME}"/data;     ln -s /logs "${NEO4J_HOME}"/logs # buildkit
# Tue, 08 Dec 2026 21:01:27 GMT
ENV PATH=/var/lib/neo4j/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:01:27 GMT
WORKDIR /var/lib/neo4j
# Tue, 08 Dec 2026 21:01:27 GMT
VOLUME [/data /logs]
# Tue, 08 Dec 2026 21:01:27 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Tue, 08 Dec 2026 21:01:27 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Tue, 08 Dec 2026 21:01:27 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:e41fcb3fb570511550f83a65981cfbbf5114048bcda8cacd52f3a069f2677cf1`  
		Last Modified: Mon, 07 Dec 2026 10:20:09 GMT  
		Size: 33.1 MB (33113723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51b28d675ab8db004c2867d4594fa878600a2d2b39a9b15bcc17d7f85611dc93`  
		Last Modified: Tue, 08 Dec 2026 21:02:01 GMT  
		Size: 85.4 MB (85416919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a616a9ad2a5b9b1a269fef35f6271c3adcc59b2396b3442f5857a01b9e04642b`  
		Last Modified: Tue, 08 Dec 2026 21:01:57 GMT  
		Size: 10.1 KB (10073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c2067387113e4095e649873eb94c60d8429bb0f3b434725e456845dd793d3b2`  
		Last Modified: Tue, 08 Dec 2026 21:02:07 GMT  
		Size: 495.7 MB (495743802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-enterprise-ubi10` - unknown; unknown

```console
$ docker pull neo4j@sha256:2678a92d54309da651830a508729085303b164a82b1e4fb41d64d25518f1a88b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (1977846 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e2b02f73631869015a73ebb0dfe63b64795dc5372d3e1e7a5cc200a03099e3c`

```dockerfile
```

-	Layers:
	-	`sha256:eceac234331584baee3e2921b29d71292f9f1597da655ca4a320073adedc84a6`  
		Last Modified: Tue, 08 Dec 2026 21:01:58 GMT  
		Size: 2.0 MB (1957692 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5dff66253f3d1595f9fb550ccfa209ee3818c41a794e6993a6c820ab4dbf889a`  
		Last Modified: Tue, 08 Dec 2026 21:01:57 GMT  
		Size: 20.2 KB (20154 bytes)  
		MIME: application/vnd.in-toto+json
