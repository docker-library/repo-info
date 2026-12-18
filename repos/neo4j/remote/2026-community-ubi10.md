## `neo4j:2026-community-ubi10`

```console
$ docker pull neo4j@sha256:4864ef6e22e4dccfaabb2f3bd3bcd2b5a90e33141a0a661e236aace461f58a74
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:2026-community-ubi10` - linux; amd64

```console
$ docker pull neo4j@sha256:f22252d3a755e9443ddc24136f5b20481bdffa698af7d6d2aa575b6fc8f22295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **393.7 MB (393651285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c629ffdba87dbb6ce844070472d1d98c181c4fe4a80436f967d6d350289b7540`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 08:46:46 GMT
ENV container oci
# Thu, 17 Dec 2026 08:46:46 GMT
COPY dir:2847b13abda71760763cfd9fb368ba6b465ee5ad5770cec2e555eb7e81e3f114 in /      
# Thu, 17 Dec 2026 08:46:47 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:46:47 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:46:47 GMT
COPY dir:180590b4804356ccbe695cfd01a0485f448493d5f452923b210870ac80910c25 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:46:47 GMT
COPY dir:180590b4804356ccbe695cfd01a0485f448493d5f452923b210870ac80910c25 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:46:47 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:46:21Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T08:46:21Z" "architecture"="x86_64" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T08:46:21Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Fri, 18 Dec 2026 21:30:16 GMT
RUN set -eux;     arch="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${arch}" in         'x86_64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini";             tini_sha="93dcc18adc78c65a028a84799ecf8ad40c936fdfc5f2a57b1acda5a8117fa82c";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-x86_64";             suexec_sha="675e7b454ad96e7631029f0b71c9ad5a6c23b553a8952ed528de1e591ca7cef0";             ;;         'aarch64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini-arm64";             tini_sha="07952557df20bfd2a95f9bef198b445e006171969499a1d361bd9e6f8e5e0e81";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-arm64";             suexec_sha="a08773d4af76a30371f8d1c93e86e8ac2b0379c9e75dce9d694c5059b0544909";             ;;         *) echo >&2 "Neo4j does not currently have a docker image for architecture $arch"; exit 1 ;;     esac;     microdnf install -y --nodocs         findutils         gnupg         gzip         hostname         java-25-openjdk-headless         jq         procps         tar         wget         which;     wget -q ${tini_url} -O /usr/bin/tini;     wget -q ${tini_url}.asc -O tini.asc;     echo "${tini_sha}"  /usr/bin/tini | sha256sum -c --strict --quiet;     chmod a+x /usr/bin/tini;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys         595E85A6B1B4779EA4DAAEC70B588DFF0527A9B7         B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify tini.asc /usr/bin/tini;     wget -q ${suexec_url} -O /usr/bin/su-exec;     echo "${suexec_sha}" /usr/bin/su-exec | sha256sum -c;     chmod +x /usr/bin/su-exec;     gpgconf --kill all;     rm -rf "$GNUPGHOME" /tini.asc;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:30:16 GMT
ENV NEO4J_SHA256=ad9ba8daaa74258e7d7d41e0dc82e388e90f802829ee1c7121bff370914188fb NEO4J_TARBALL=neo4j-community-2026.11.0-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Fri, 18 Dec 2026 21:30:16 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-2026.11.0-unix.tar.gz
# Fri, 18 Dec 2026 21:30:16 GMT
COPY ./local-package/* /startup/ # buildkit
# Fri, 18 Dec 2026 21:30:21 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-2026.11.0-unix.tar.gz
RUN set -eux;     groupadd --gid 7474 --system neo4j && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j;     curl --fail --silent --show-error --location --remote-name ${NEO4J_URI};     echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet;     tar --extract --file ${NEO4J_TARBALL} --directory /var/lib;     mv /var/lib/neo4j-* "${NEO4J_HOME}";     rm ${NEO4J_TARBALL};     sed -i 's/Package Type:.*/Package Type: docker ubi10/' $NEO4J_HOME/packaging_info;     mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report;     mv "${NEO4J_HOME}"/data /data;     mv "${NEO4J_HOME}"/logs /logs;     chown -R neo4j:neo4j /data;     chmod -R 777 /data;     chown -R neo4j:neo4j /logs;     chmod -R 777 /logs;     chown -R neo4j:neo4j "${NEO4J_HOME}";     chmod -R 777 "${NEO4J_HOME}";     chmod -R 755 "${NEO4J_HOME}/bin";     ln -s /data "${NEO4J_HOME}"/data;     ln -s /logs "${NEO4J_HOME}"/logs # buildkit
# Fri, 18 Dec 2026 21:30:21 GMT
ENV PATH=/var/lib/neo4j/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:30:21 GMT
WORKDIR /var/lib/neo4j
# Fri, 18 Dec 2026 21:30:21 GMT
VOLUME [/data /logs]
# Fri, 18 Dec 2026 21:30:21 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Fri, 18 Dec 2026 21:30:21 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:30:21 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:f7e598e26ccad8d8dc720363bf07e36c206a75b636bd7e5f48306f35f03479cd`  
		Last Modified: Thu, 17 Dec 2026 11:42:00 GMT  
		Size: 35.0 MB (35011186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3c2a19aa78d424a808dac396c6bc85967a1dca19a06783db00e99dd68887ebe`  
		Last Modified: Fri, 18 Dec 2026 21:31:08 GMT  
		Size: 100.9 MB (100890548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:208a432b97c93e519df30e20b511bc5ef8ec97eeac68947d6f8c95a705785976`  
		Last Modified: Fri, 18 Dec 2026 21:31:04 GMT  
		Size: 10.0 KB (10038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71bf1d2dca49572ae1616fe67a994c836e0efd74decf54cfcba307ed75e38ef0`  
		Last Modified: Fri, 18 Dec 2026 21:31:11 GMT  
		Size: 257.7 MB (257739481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-community-ubi10` - unknown; unknown

```console
$ docker pull neo4j@sha256:6f7da0d9cc8b496bc117ba38e7e2043a32c60577041a598e2e8f4bf44fa30730
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (1985603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0212ad03fa0520b5babace53de7605a65cac66c1e86a32633f8ca04dadef86d`

```dockerfile
```

-	Layers:
	-	`sha256:faa0d20aa0f9842042ec6a5b7cad8f6f6ed92d10e14c4bea0e620e4c7634a2ce`  
		Last Modified: Fri, 18 Dec 2026 21:31:04 GMT  
		Size: 2.0 MB (1963996 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca96b3b052c15dd2de2b9718bc478403855f6d49c946baa0010cc550578a2dce`  
		Last Modified: Fri, 18 Dec 2026 21:31:04 GMT  
		Size: 21.6 KB (21607 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:2026-community-ubi10` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:80baa43ee3187a5eca261a25d2f1e4c82ed560dae2d040ab7f846a190721d311
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **390.5 MB (390464531 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dce87423584d79149f569ce1aadb80eceee777268ece61a7dde9c29a23efff85`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 08:49:52 GMT
ENV container oci
# Thu, 17 Dec 2026 08:49:53 GMT
COPY dir:2e946d3cf8fc78881e6b163e86a45240079b3d1628d3b0d4729e6f94043550fd in /      
# Thu, 17 Dec 2026 08:49:53 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:49:53 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:49:54 GMT
COPY dir:e523e3a3d08eb61231653f7d4b77fc637ac895f91c0c0b13e3996874b2477465 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:49:54 GMT
COPY dir:e523e3a3d08eb61231653f7d4b77fc637ac895f91c0c0b13e3996874b2477465 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:49:54 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:49:22Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T08:49:22Z" "architecture"="aarch64" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T08:49:22Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Fri, 18 Dec 2026 21:29:23 GMT
RUN set -eux;     arch="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${arch}" in         'x86_64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini";             tini_sha="93dcc18adc78c65a028a84799ecf8ad40c936fdfc5f2a57b1acda5a8117fa82c";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-x86_64";             suexec_sha="675e7b454ad96e7631029f0b71c9ad5a6c23b553a8952ed528de1e591ca7cef0";             ;;         'aarch64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini-arm64";             tini_sha="07952557df20bfd2a95f9bef198b445e006171969499a1d361bd9e6f8e5e0e81";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-arm64";             suexec_sha="a08773d4af76a30371f8d1c93e86e8ac2b0379c9e75dce9d694c5059b0544909";             ;;         *) echo >&2 "Neo4j does not currently have a docker image for architecture $arch"; exit 1 ;;     esac;     microdnf install -y --nodocs         findutils         gnupg         gzip         hostname         java-25-openjdk-headless         jq         procps         tar         wget         which;     wget -q ${tini_url} -O /usr/bin/tini;     wget -q ${tini_url}.asc -O tini.asc;     echo "${tini_sha}"  /usr/bin/tini | sha256sum -c --strict --quiet;     chmod a+x /usr/bin/tini;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys         595E85A6B1B4779EA4DAAEC70B588DFF0527A9B7         B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify tini.asc /usr/bin/tini;     wget -q ${suexec_url} -O /usr/bin/su-exec;     echo "${suexec_sha}" /usr/bin/su-exec | sha256sum -c;     chmod +x /usr/bin/su-exec;     gpgconf --kill all;     rm -rf "$GNUPGHOME" /tini.asc;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:29:23 GMT
ENV NEO4J_SHA256=ad9ba8daaa74258e7d7d41e0dc82e388e90f802829ee1c7121bff370914188fb NEO4J_TARBALL=neo4j-community-2026.11.0-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Fri, 18 Dec 2026 21:29:23 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-2026.11.0-unix.tar.gz
# Fri, 18 Dec 2026 21:29:23 GMT
COPY ./local-package/* /startup/ # buildkit
# Fri, 18 Dec 2026 21:29:28 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-2026.11.0-unix.tar.gz
RUN set -eux;     groupadd --gid 7474 --system neo4j && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j;     curl --fail --silent --show-error --location --remote-name ${NEO4J_URI};     echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet;     tar --extract --file ${NEO4J_TARBALL} --directory /var/lib;     mv /var/lib/neo4j-* "${NEO4J_HOME}";     rm ${NEO4J_TARBALL};     sed -i 's/Package Type:.*/Package Type: docker ubi10/' $NEO4J_HOME/packaging_info;     mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report;     mv "${NEO4J_HOME}"/data /data;     mv "${NEO4J_HOME}"/logs /logs;     chown -R neo4j:neo4j /data;     chmod -R 777 /data;     chown -R neo4j:neo4j /logs;     chmod -R 777 /logs;     chown -R neo4j:neo4j "${NEO4J_HOME}";     chmod -R 777 "${NEO4J_HOME}";     chmod -R 755 "${NEO4J_HOME}/bin";     ln -s /data "${NEO4J_HOME}"/data;     ln -s /logs "${NEO4J_HOME}"/logs # buildkit
# Fri, 18 Dec 2026 21:29:28 GMT
ENV PATH=/var/lib/neo4j/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:29:28 GMT
WORKDIR /var/lib/neo4j
# Fri, 18 Dec 2026 21:29:28 GMT
VOLUME [/data /logs]
# Fri, 18 Dec 2026 21:29:28 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Fri, 18 Dec 2026 21:29:28 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:29:28 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:e9decb61565f37024b545f5d50795b848df92cee11a4189e3f1338d44e136b16`  
		Last Modified: Thu, 17 Dec 2026 11:42:01 GMT  
		Size: 33.2 MB (33179479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cb16fe6f24a2b31740217e4b7f1bde1b6bce98e9e418fa0c81625af70892c82`  
		Last Modified: Fri, 18 Dec 2026 21:30:20 GMT  
		Size: 99.5 MB (99535494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07d1b9d100b2b612ae0f71b2db0397ac6347a4add11b04eae0d352df00ea716a`  
		Last Modified: Fri, 18 Dec 2026 21:30:16 GMT  
		Size: 10.0 KB (10038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec6847d154e29e28ebbf1b065c67fcfe87cded0405d86254ab5b8b59fa5aa41e`  
		Last Modified: Fri, 18 Dec 2026 21:30:23 GMT  
		Size: 257.7 MB (257739488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-community-ubi10` - unknown; unknown

```console
$ docker pull neo4j@sha256:2a9d818c8bbdc8a15a14c368531ff0e577e50eaeeabaed7fe680730999248131
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (1985064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb8df78daf858eaeed26ccaee8c7a49c9ac3072b9d1f2900472354c6e31c0acb`

```dockerfile
```

-	Layers:
	-	`sha256:d90365c7701607b9f46cbb4910b1e72f4c8f3a327177597fd5eb5954c2676748`  
		Last Modified: Fri, 18 Dec 2026 21:30:16 GMT  
		Size: 2.0 MB (1963300 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c8f4ee5e08325150d8c3d5993b028a21690a15d63dc25823b81ac8c903fd11a0`  
		Last Modified: Fri, 18 Dec 2026 21:30:16 GMT  
		Size: 21.8 KB (21764 bytes)  
		MIME: application/vnd.in-toto+json
