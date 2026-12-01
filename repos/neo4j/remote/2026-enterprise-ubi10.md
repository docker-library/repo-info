## `neo4j:2026-enterprise-ubi10`

```console
$ docker pull neo4j@sha256:aa646805253b080aeab805f85412b29f4e1cf5da2e08695d3dc47cbbcf3f6f72
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:2026-enterprise-ubi10` - linux; amd64

```console
$ docker pull neo4j@sha256:15849fb79350e7752f2fb34fafee342223fdfbd5e3a8c2b4d40b4f6178d79c7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **573.5 MB (573489633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:652bfa38dbbc0b85bf0bf633e4eddfabea447cd642f1b4f655d70e4f516e59bc`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:51:40 GMT
ENV container oci
# Mon, 30 Nov 2026 23:51:40 GMT
COPY dir:93c30c698c804eecc26888f75b2eebad9ba385bdd5823ab95b81de9ba66eca23 in /      
# Mon, 30 Nov 2026 23:51:40 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:51:40 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:51:41 GMT
COPY dir:9e2d4536eafeab71632e3e17ebd303633d5cc9415880e13b47546f9b278e537e in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:51:41 GMT
COPY dir:9e2d4536eafeab71632e3e17ebd303633d5cc9415880e13b47546f9b278e537e in /root/buildinfo/      
# Mon, 30 Nov 2026 23:51:41 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:51:18Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:51:18Z" "architecture"="x86_64" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:51:18Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:54:05 GMT
RUN set -eux;     arch="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${arch}" in         'x86_64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini";             tini_sha="93dcc18adc78c65a028a84799ecf8ad40c936fdfc5f2a57b1acda5a8117fa82c";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-x86_64";             suexec_sha="675e7b454ad96e7631029f0b71c9ad5a6c23b553a8952ed528de1e591ca7cef0";             ;;         'aarch64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini-arm64";             tini_sha="07952557df20bfd2a95f9bef198b445e006171969499a1d361bd9e6f8e5e0e81";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-arm64";             suexec_sha="a08773d4af76a30371f8d1c93e86e8ac2b0379c9e75dce9d694c5059b0544909";             ;;         *) echo >&2 "Neo4j does not currently have a docker image for architecture $arch"; exit 1 ;;     esac;     microdnf install -y --nodocs         findutils         gnupg         gzip         hostname         java-25-openjdk-headless         jq         procps         tar         wget         which;     wget -q ${tini_url} -O /usr/bin/tini;     wget -q ${tini_url}.asc -O tini.asc;     echo "${tini_sha}"  /usr/bin/tini | sha256sum -c --strict --quiet;     chmod a+x /usr/bin/tini;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys         595E85A6B1B4779EA4DAAEC70B588DFF0527A9B7         B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify tini.asc /usr/bin/tini;     wget -q ${suexec_url} -O /usr/bin/su-exec;     echo "${suexec_sha}" /usr/bin/su-exec | sha256sum -c;     chmod +x /usr/bin/su-exec;     gpgconf --kill all;     rm -rf "$GNUPGHOME" /tini.asc;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:54:05 GMT
ENV NEO4J_SHA256=46a1484145d57073a6094b1ac958bf6ae1ec25b5f6969f248d1403df46715950 NEO4J_TARBALL=neo4j-enterprise-2026.10.2-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Tue, 01 Dec 2026 18:54:05 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.10.2-unix.tar.gz
# Tue, 01 Dec 2026 18:54:05 GMT
COPY ./local-package/* /startup/ # buildkit
# Tue, 01 Dec 2026 18:54:14 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.10.2-unix.tar.gz
RUN set -eux;     groupadd --gid 7474 --system neo4j && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j;     curl --fail --silent --show-error --location --remote-name ${NEO4J_URI};     echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet;     tar --extract --file ${NEO4J_TARBALL} --directory /var/lib;     mv /var/lib/neo4j-* "${NEO4J_HOME}";     rm ${NEO4J_TARBALL};     sed -i 's/Package Type:.*/Package Type: docker ubi10/' $NEO4J_HOME/packaging_info;     mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report;     mv "${NEO4J_HOME}"/data /data;     mv "${NEO4J_HOME}"/logs /logs;     chown -R neo4j:neo4j /data;     chmod -R 777 /data;     chown -R neo4j:neo4j /logs;     chmod -R 777 /logs;     chown -R neo4j:neo4j "${NEO4J_HOME}";     chmod -R 777 "${NEO4J_HOME}";     chmod -R 755 "${NEO4J_HOME}/bin";     ln -s /data "${NEO4J_HOME}"/data;     ln -s /logs "${NEO4J_HOME}"/logs # buildkit
# Tue, 01 Dec 2026 18:54:14 GMT
ENV PATH=/var/lib/neo4j/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:54:14 GMT
WORKDIR /var/lib/neo4j
# Tue, 01 Dec 2026 18:54:14 GMT
VOLUME [/data /logs]
# Tue, 01 Dec 2026 18:54:14 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Tue, 01 Dec 2026 18:54:14 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:54:14 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:ffe9628f44f92d3fbd6eb6d37ec2fdc5070b3677df264e1632311f6dce4746af`  
		Last Modified: Tue, 01 Dec 2026 01:29:49 GMT  
		Size: 35.0 MB (34984222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed254742439bf136a67e835a1be90866770dff50476f0bdff47e2d872f2670dc`  
		Last Modified: Tue, 01 Dec 2026 18:54:42 GMT  
		Size: 100.8 MB (100827888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:201841ecec364b6440f8e2a3f3570ea3200a1974548e794cf021124a37aa62ca`  
		Last Modified: Tue, 01 Dec 2026 18:54:38 GMT  
		Size: 10.0 KB (10040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1137143e414accbce9d623a77096ddc1e93187e3a51af9ea932b46eb92b81b2a`  
		Last Modified: Tue, 01 Dec 2026 18:54:47 GMT  
		Size: 437.7 MB (437667451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-enterprise-ubi10` - unknown; unknown

```console
$ docker pull neo4j@sha256:76b2323b8717708b4303702599f4085d09c9d45eed62c4cc5baccd4a159f8f3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2090371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c7be28c8f998aa4d2294fe3aa9003dc994b96dfc1f89b30d28d2fd9496c64ed`

```dockerfile
```

-	Layers:
	-	`sha256:dbb562776076ff878293da15cddfe7982c3fcb716f299d3c55548a35d8ef032b`  
		Last Modified: Tue, 01 Dec 2026 18:54:38 GMT  
		Size: 2.1 MB (2069969 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02cb030278eedfd276462cbf9bca0c7f1f452c7e5d178bd273a372894f5a968b`  
		Last Modified: Tue, 01 Dec 2026 18:54:38 GMT  
		Size: 20.4 KB (20402 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:2026-enterprise-ubi10` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:cca9eed14e23495b607f9e924e8fdb164d7f8bd53fdeaf0641c46a8ce0ffaf04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **570.2 MB (570223354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8057553fd5f819f0ea65170ed74fc4af5a4f1fb41c1762784930012264530021`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:55:12 GMT
ENV container oci
# Mon, 30 Nov 2026 23:55:13 GMT
COPY dir:e2a84473a56085c160b8c4a2910a9413e76c3040e43a2b926b7675f505888ace in /      
# Mon, 30 Nov 2026 23:55:14 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:55:14 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:55:14 GMT
COPY dir:f280b9334e69ecc18cc5e38307a7ab65616dba7d3cb4d9fedc419597798d0e63 in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:55:15 GMT
COPY dir:f280b9334e69ecc18cc5e38307a7ab65616dba7d3cb4d9fedc419597798d0e63 in /root/buildinfo/      
# Mon, 30 Nov 2026 23:55:15 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:54:43Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:54:43Z" "architecture"="aarch64" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:54:43Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:43:31 GMT
RUN set -eux;     arch="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${arch}" in         'x86_64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini";             tini_sha="93dcc18adc78c65a028a84799ecf8ad40c936fdfc5f2a57b1acda5a8117fa82c";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-x86_64";             suexec_sha="675e7b454ad96e7631029f0b71c9ad5a6c23b553a8952ed528de1e591ca7cef0";             ;;         'aarch64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini-arm64";             tini_sha="07952557df20bfd2a95f9bef198b445e006171969499a1d361bd9e6f8e5e0e81";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-arm64";             suexec_sha="a08773d4af76a30371f8d1c93e86e8ac2b0379c9e75dce9d694c5059b0544909";             ;;         *) echo >&2 "Neo4j does not currently have a docker image for architecture $arch"; exit 1 ;;     esac;     microdnf install -y --nodocs         findutils         gnupg         gzip         hostname         java-25-openjdk-headless         jq         procps         tar         wget         which;     wget -q ${tini_url} -O /usr/bin/tini;     wget -q ${tini_url}.asc -O tini.asc;     echo "${tini_sha}"  /usr/bin/tini | sha256sum -c --strict --quiet;     chmod a+x /usr/bin/tini;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys         595E85A6B1B4779EA4DAAEC70B588DFF0527A9B7         B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify tini.asc /usr/bin/tini;     wget -q ${suexec_url} -O /usr/bin/su-exec;     echo "${suexec_sha}" /usr/bin/su-exec | sha256sum -c;     chmod +x /usr/bin/su-exec;     gpgconf --kill all;     rm -rf "$GNUPGHOME" /tini.asc;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:43:31 GMT
ENV NEO4J_SHA256=46a1484145d57073a6094b1ac958bf6ae1ec25b5f6969f248d1403df46715950 NEO4J_TARBALL=neo4j-enterprise-2026.10.2-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Tue, 01 Dec 2026 18:43:31 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.10.2-unix.tar.gz
# Tue, 01 Dec 2026 18:43:31 GMT
COPY ./local-package/* /startup/ # buildkit
# Tue, 01 Dec 2026 18:43:53 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.10.2-unix.tar.gz
RUN set -eux;     groupadd --gid 7474 --system neo4j && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j;     curl --fail --silent --show-error --location --remote-name ${NEO4J_URI};     echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet;     tar --extract --file ${NEO4J_TARBALL} --directory /var/lib;     mv /var/lib/neo4j-* "${NEO4J_HOME}";     rm ${NEO4J_TARBALL};     sed -i 's/Package Type:.*/Package Type: docker ubi10/' $NEO4J_HOME/packaging_info;     mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report;     mv "${NEO4J_HOME}"/data /data;     mv "${NEO4J_HOME}"/logs /logs;     chown -R neo4j:neo4j /data;     chmod -R 777 /data;     chown -R neo4j:neo4j /logs;     chmod -R 777 /logs;     chown -R neo4j:neo4j "${NEO4J_HOME}";     chmod -R 777 "${NEO4J_HOME}";     chmod -R 755 "${NEO4J_HOME}/bin";     ln -s /data "${NEO4J_HOME}"/data;     ln -s /logs "${NEO4J_HOME}"/logs # buildkit
# Tue, 01 Dec 2026 18:43:53 GMT
ENV PATH=/var/lib/neo4j/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:43:53 GMT
WORKDIR /var/lib/neo4j
# Tue, 01 Dec 2026 18:43:53 GMT
VOLUME [/data /logs]
# Tue, 01 Dec 2026 18:43:53 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Tue, 01 Dec 2026 18:43:53 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:43:53 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:7c6153e3c74a04c1030ee1e9ccc9d64fd7ddf77dc403175150b4e4abc6017418`  
		Last Modified: Tue, 01 Dec 2026 03:19:02 GMT  
		Size: 33.1 MB (33075627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4622c29e9d89b57801b966d9e8c45a82840b91b160f66a5c8ddfc2bde96463e1`  
		Last Modified: Tue, 01 Dec 2026 18:44:25 GMT  
		Size: 99.5 MB (99470233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b94fff292d4daf7494bc1ce975222d7ccaa61546f30733ab40dec36583e63ad3`  
		Last Modified: Tue, 01 Dec 2026 18:44:20 GMT  
		Size: 10.0 KB (10040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c7b46300c9129f99235b92114fc4eec98e4361c61cd00abb089e09f886632c0`  
		Last Modified: Tue, 01 Dec 2026 18:44:31 GMT  
		Size: 437.7 MB (437667422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-enterprise-ubi10` - unknown; unknown

```console
$ docker pull neo4j@sha256:8b6089fb17d7931b4dee3410f30c21464c269258bb790cc8fb1826b8e714bba1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2089737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e54a4e6b423146eaeb10a3bc67d85f010c6e23016f03cca599bb07ffcf5ece8`

```dockerfile
```

-	Layers:
	-	`sha256:6162b592da28241a8a3742446be8ddd02f0eaf7d4c41e47b66fe277c1c52956e`  
		Last Modified: Tue, 01 Dec 2026 18:44:21 GMT  
		Size: 2.1 MB (2069225 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96f414493d3b6f2b477cc5c32f039826884e679fecfb79fea8ec65e5a439359e`  
		Last Modified: Tue, 01 Dec 2026 18:44:20 GMT  
		Size: 20.5 KB (20512 bytes)  
		MIME: application/vnd.in-toto+json
