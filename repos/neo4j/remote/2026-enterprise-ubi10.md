## `neo4j:2026-enterprise-ubi10`

```console
$ docker pull neo4j@sha256:c32514059e0970c569280ce4d43c17ff23d8e4c471789b473a643288b34c28ad
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:2026-enterprise-ubi10` - linux; amd64

```console
$ docker pull neo4j@sha256:68e4a292fcaa4033f1899999d474e340532f24bf1ea89104e54f00ff91a18580
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **578.4 MB (578408561 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9cceb1ae7c59d025203926011ae696514f264e4badaadcb1a02774525949e44a`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:29:01 GMT
ENV container oci
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:732338dc385b78590e0e1fb350991a757e80a1fd8536a5c53661c25aa08d67e2 in /      
# Tue, 22 Dec 2026 11:29:02 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:29:02 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:e70852458ec9cb82c9f3a2c0fa94ccf8c25f29201713759dd42dde8e8e758808 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:e70852458ec9cb82c9f3a2c0fa94ccf8c25f29201713759dd42dde8e8e758808 in /root/buildinfo/      
# Tue, 22 Dec 2026 11:29:02 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:28:40Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:28:40Z" "architecture"="x86_64" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:28:40Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 21:52:15 GMT
RUN set -eux;     arch="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${arch}" in         'x86_64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini";             tini_sha="93dcc18adc78c65a028a84799ecf8ad40c936fdfc5f2a57b1acda5a8117fa82c";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-x86_64";             suexec_sha="675e7b454ad96e7631029f0b71c9ad5a6c23b553a8952ed528de1e591ca7cef0";             ;;         'aarch64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini-arm64";             tini_sha="07952557df20bfd2a95f9bef198b445e006171969499a1d361bd9e6f8e5e0e81";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-arm64";             suexec_sha="a08773d4af76a30371f8d1c93e86e8ac2b0379c9e75dce9d694c5059b0544909";             ;;         *) echo >&2 "Neo4j does not currently have a docker image for architecture $arch"; exit 1 ;;     esac;     microdnf install -y --nodocs         findutils         gnupg         gzip         hostname         java-25-openjdk-headless         jq         procps         tar         wget         which;     wget -q ${tini_url} -O /usr/bin/tini;     wget -q ${tini_url}.asc -O tini.asc;     echo "${tini_sha}"  /usr/bin/tini | sha256sum -c --strict --quiet;     chmod a+x /usr/bin/tini;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys         595E85A6B1B4779EA4DAAEC70B588DFF0527A9B7         B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify tini.asc /usr/bin/tini;     wget -q ${suexec_url} -O /usr/bin/su-exec;     echo "${suexec_sha}" /usr/bin/su-exec | sha256sum -c;     chmod +x /usr/bin/su-exec;     gpgconf --kill all;     rm -rf "$GNUPGHOME" /tini.asc;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:52:15 GMT
ENV NEO4J_SHA256=62dc802466f9d3696ef90eb6ae1dee93d174cb6168ea7542335a92c66f7dcde4 NEO4J_TARBALL=neo4j-enterprise-2026.11.0-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Mon, 28 Dec 2026 21:52:15 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.11.0-unix.tar.gz
# Mon, 28 Dec 2026 21:52:15 GMT
COPY ./local-package/* /startup/ # buildkit
# Mon, 28 Dec 2026 21:52:23 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.11.0-unix.tar.gz
RUN set -eux;     groupadd --gid 7474 --system neo4j && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j;     curl --fail --silent --show-error --location --remote-name ${NEO4J_URI};     echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet;     tar --extract --file ${NEO4J_TARBALL} --directory /var/lib;     mv /var/lib/neo4j-* "${NEO4J_HOME}";     rm ${NEO4J_TARBALL};     sed -i 's/Package Type:.*/Package Type: docker ubi10/' $NEO4J_HOME/packaging_info;     mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report;     mv "${NEO4J_HOME}"/data /data;     mv "${NEO4J_HOME}"/logs /logs;     chown -R neo4j:neo4j /data;     chmod -R 777 /data;     chown -R neo4j:neo4j /logs;     chmod -R 777 /logs;     chown -R neo4j:neo4j "${NEO4J_HOME}";     chmod -R 777 "${NEO4J_HOME}";     chmod -R 755 "${NEO4J_HOME}/bin";     ln -s /data "${NEO4J_HOME}"/data;     ln -s /logs "${NEO4J_HOME}"/logs # buildkit
# Mon, 28 Dec 2026 21:52:23 GMT
ENV PATH=/var/lib/neo4j/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:52:23 GMT
WORKDIR /var/lib/neo4j
# Mon, 28 Dec 2026 21:52:23 GMT
VOLUME [/data /logs]
# Mon, 28 Dec 2026 21:52:23 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Mon, 28 Dec 2026 21:52:23 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:52:23 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:ced1ca398d72f65863e4b06485edfdec687296431ed4471452505c5e70d07589`  
		Last Modified: Tue, 22 Dec 2026 18:10:45 GMT  
		Size: 35.0 MB (35020897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f540013e6634b2e7feba33d1c85c34964cb85f60457f121ed8a3b40035f945b`  
		Last Modified: Mon, 28 Dec 2026 21:53:14 GMT  
		Size: 100.9 MB (100890188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ae80e18e516a084734fd16dd03825c8931d0bf10488169f858298f7a02077ec`  
		Last Modified: Mon, 28 Dec 2026 21:53:10 GMT  
		Size: 10.0 KB (10039 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e147733a1fd1f46e35dddb5c2a3eb1d839648001160390f9c4553882490a7f9`  
		Last Modified: Mon, 28 Dec 2026 21:53:20 GMT  
		Size: 442.5 MB (442487405 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-enterprise-ubi10` - unknown; unknown

```console
$ docker pull neo4j@sha256:5bef3a2229d15d9fdb157650e3391505caa1b7a81148516302feea75ca45c9e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2505292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3abc86b093aea37360b9d952d82658b416561b13451cd546f8ce59ef9612e986`

```dockerfile
```

-	Layers:
	-	`sha256:b7f04b751be89f0bb4fff6d3be01438e2ba8c012fb787c5d26517e941f6d721b`  
		Last Modified: Mon, 28 Dec 2026 21:53:10 GMT  
		Size: 2.5 MB (2484889 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c917fe6a4fa732f1aff21042b67161aab3321ee1ccf375fb27272af150230afb`  
		Last Modified: Mon, 28 Dec 2026 21:53:10 GMT  
		Size: 20.4 KB (20403 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:2026-enterprise-ubi10` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:323574d14043974683b93614a9cfd56e3cc0e13ac9fc72816e78e9b70d0b565c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **575.2 MB (575208800 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3d67eb1f27a6b5dd4a413ff09c0ccf09bbeb7eeb1f8012b0cbdd6be4d8efc16`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:32:35 GMT
ENV container oci
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:8f60e79770a619023bad870d62d31d144f4879f49c9df9ddd074405356e0e1d7 in /      
# Tue, 22 Dec 2026 11:32:36 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:32:36 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:811b3b750ca5e0f31a2fce5cc455becfd63195699a6902dad0673db675110d50 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:811b3b750ca5e0f31a2fce5cc455becfd63195699a6902dad0673db675110d50 in /root/buildinfo/      
# Tue, 22 Dec 2026 11:32:37 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:32:14Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:32:14Z" "architecture"="aarch64" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:32:14Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 21:51:04 GMT
RUN set -eux;     arch="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${arch}" in         'x86_64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini";             tini_sha="93dcc18adc78c65a028a84799ecf8ad40c936fdfc5f2a57b1acda5a8117fa82c";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-x86_64";             suexec_sha="675e7b454ad96e7631029f0b71c9ad5a6c23b553a8952ed528de1e591ca7cef0";             ;;         'aarch64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini-arm64";             tini_sha="07952557df20bfd2a95f9bef198b445e006171969499a1d361bd9e6f8e5e0e81";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-arm64";             suexec_sha="a08773d4af76a30371f8d1c93e86e8ac2b0379c9e75dce9d694c5059b0544909";             ;;         *) echo >&2 "Neo4j does not currently have a docker image for architecture $arch"; exit 1 ;;     esac;     microdnf install -y --nodocs         findutils         gnupg         gzip         hostname         java-25-openjdk-headless         jq         procps         tar         wget         which;     wget -q ${tini_url} -O /usr/bin/tini;     wget -q ${tini_url}.asc -O tini.asc;     echo "${tini_sha}"  /usr/bin/tini | sha256sum -c --strict --quiet;     chmod a+x /usr/bin/tini;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys         595E85A6B1B4779EA4DAAEC70B588DFF0527A9B7         B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify tini.asc /usr/bin/tini;     wget -q ${suexec_url} -O /usr/bin/su-exec;     echo "${suexec_sha}" /usr/bin/su-exec | sha256sum -c;     chmod +x /usr/bin/su-exec;     gpgconf --kill all;     rm -rf "$GNUPGHOME" /tini.asc;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:51:04 GMT
ENV NEO4J_SHA256=62dc802466f9d3696ef90eb6ae1dee93d174cb6168ea7542335a92c66f7dcde4 NEO4J_TARBALL=neo4j-enterprise-2026.11.0-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Mon, 28 Dec 2026 21:51:04 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.11.0-unix.tar.gz
# Mon, 28 Dec 2026 21:51:04 GMT
COPY ./local-package/* /startup/ # buildkit
# Mon, 28 Dec 2026 21:51:14 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.11.0-unix.tar.gz
RUN set -eux;     groupadd --gid 7474 --system neo4j && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j;     curl --fail --silent --show-error --location --remote-name ${NEO4J_URI};     echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet;     tar --extract --file ${NEO4J_TARBALL} --directory /var/lib;     mv /var/lib/neo4j-* "${NEO4J_HOME}";     rm ${NEO4J_TARBALL};     sed -i 's/Package Type:.*/Package Type: docker ubi10/' $NEO4J_HOME/packaging_info;     mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report;     mv "${NEO4J_HOME}"/data /data;     mv "${NEO4J_HOME}"/logs /logs;     chown -R neo4j:neo4j /data;     chmod -R 777 /data;     chown -R neo4j:neo4j /logs;     chmod -R 777 /logs;     chown -R neo4j:neo4j "${NEO4J_HOME}";     chmod -R 777 "${NEO4J_HOME}";     chmod -R 755 "${NEO4J_HOME}/bin";     ln -s /data "${NEO4J_HOME}"/data;     ln -s /logs "${NEO4J_HOME}"/logs # buildkit
# Mon, 28 Dec 2026 21:51:14 GMT
ENV PATH=/var/lib/neo4j/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:51:14 GMT
WORKDIR /var/lib/neo4j
# Mon, 28 Dec 2026 21:51:14 GMT
VOLUME [/data /logs]
# Mon, 28 Dec 2026 21:51:14 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Mon, 28 Dec 2026 21:51:14 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:51:14 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:e2ea104ebf35a43122df6f9e7a57a388e00dab29820d57763f5fbf61a15707a6`  
		Last Modified: Tue, 22 Dec 2026 18:20:21 GMT  
		Size: 33.2 MB (33179748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32cbaa1cb03ec8917db554c34df4a4ec889cd4afbee2192eafd48b87452db0aa`  
		Last Modified: Mon, 28 Dec 2026 21:52:12 GMT  
		Size: 99.5 MB (99531624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91b18c90db02b3093ebb250a9b18622750cdeebdb7f9e20053388e65ec1306e`  
		Last Modified: Mon, 28 Dec 2026 21:52:08 GMT  
		Size: 10.0 KB (10040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c51000d7ca2adef1a8e839180c8a5913f856e07da3dabbc2102f9cfd6012a60`  
		Last Modified: Mon, 28 Dec 2026 21:52:17 GMT  
		Size: 442.5 MB (442487356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-enterprise-ubi10` - unknown; unknown

```console
$ docker pull neo4j@sha256:8e2aaa57dad06f2c1d18f629c8dc1ac143cc5269fa46a622cff15276c39b2917
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2504657 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4ddcd3b96ff1d43ef0df565672819c5e684b8b766dae8a7195670d7e2434245`

```dockerfile
```

-	Layers:
	-	`sha256:d9a5562f42e8698491c3c5120cc2149a4642987d303f3ca29209a09b27897973`  
		Last Modified: Mon, 28 Dec 2026 21:52:08 GMT  
		Size: 2.5 MB (2484145 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c78f2dde96f2f4dc88813065cdcd3a145986f34605687795bf718e233dcb1b`  
		Last Modified: Mon, 28 Dec 2026 21:52:08 GMT  
		Size: 20.5 KB (20512 bytes)  
		MIME: application/vnd.in-toto+json
