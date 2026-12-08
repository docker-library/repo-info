## `neo4j:5-enterprise-ubi10`

```console
$ docker pull neo4j@sha256:df305dcaf653e590c4b072ada6da1f3116c3a52c4870dfed7b54c41b548d7bb0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:5-enterprise-ubi10` - linux; amd64

```console
$ docker pull neo4j@sha256:4f969c4e579ef3e2a1f88484bef6e1179d6a2773b9211860888f489ce94e789c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **616.0 MB (616048863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b897972f4c670ac563021a511fc3732fea878048f37a37d985a1786252a897fd`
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
# Tue, 08 Dec 2026 17:57:55 GMT
RUN set -eux;     arch="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${arch}" in         'x86_64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini";             tini_sha="93dcc18adc78c65a028a84799ecf8ad40c936fdfc5f2a57b1acda5a8117fa82c";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-x86_64";             suexec_sha="675e7b454ad96e7631029f0b71c9ad5a6c23b553a8952ed528de1e591ca7cef0";             ;;         'aarch64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini-arm64";             tini_sha="07952557df20bfd2a95f9bef198b445e006171969499a1d361bd9e6f8e5e0e81";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-arm64";             suexec_sha="a08773d4af76a30371f8d1c93e86e8ac2b0379c9e75dce9d694c5059b0544909";             ;;         *) echo >&2 "Neo4j does not currently have a docker image for architecture $arch"; exit 1 ;;     esac;     microdnf install -y --nodocs         findutils         gnupg         gzip         hostname         java-21-openjdk-headless         jq         procps         tar         wget         which;     wget -q ${tini_url} -O /usr/bin/tini;     wget -q ${tini_url}.asc -O tini.asc;     echo "${tini_sha}"  /usr/bin/tini | sha256sum -c --strict --quiet;     chmod a+x /usr/bin/tini;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys         595E85A6B1B4779EA4DAAEC70B588DFF0527A9B7         B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify tini.asc /usr/bin/tini;     wget -q ${suexec_url} -O /usr/bin/su-exec;     echo "${suexec_sha}" /usr/bin/su-exec | sha256sum -c;     chmod +x /usr/bin/su-exec;     gpgconf --kill all;     rm -rf "$GNUPGHOME" /tini.asc;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 17:57:55 GMT
ENV NEO4J_SHA256=d2e8b15cee658e0064952b9307c597179dee934692109f7f1d9e1fc440fa9d9a NEO4J_TARBALL=neo4j-enterprise-5.26.34-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Tue, 08 Dec 2026 17:57:55 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.34-unix.tar.gz
# Tue, 08 Dec 2026 17:57:55 GMT
COPY ./local-package/* /startup/ # buildkit
# Tue, 08 Dec 2026 17:58:05 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.34-unix.tar.gz
RUN set -eux;     groupadd --gid 7474 --system neo4j && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j;     curl --fail --silent --show-error --location --remote-name ${NEO4J_URI};     echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet;     tar --extract --file ${NEO4J_TARBALL} --directory /var/lib;     mv /var/lib/neo4j-* "${NEO4J_HOME}";     rm ${NEO4J_TARBALL};     sed -i 's/Package Type:.*/Package Type: docker ubi10/' $NEO4J_HOME/packaging_info;     mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report;     mv "${NEO4J_HOME}"/data /data;     mv "${NEO4J_HOME}"/logs /logs;     chown -R neo4j:neo4j /data;     chmod -R 777 /data;     chown -R neo4j:neo4j /logs;     chmod -R 777 /logs;     chown -R neo4j:neo4j "${NEO4J_HOME}";     chmod -R 777 "${NEO4J_HOME}";     chmod -R 755 "${NEO4J_HOME}/bin";     ln -s /data "${NEO4J_HOME}"/data;     ln -s /logs "${NEO4J_HOME}"/logs # buildkit
# Tue, 08 Dec 2026 17:58:05 GMT
ENV PATH=/var/lib/neo4j/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 17:58:05 GMT
WORKDIR /var/lib/neo4j
# Tue, 08 Dec 2026 17:58:05 GMT
VOLUME [/data /logs]
# Tue, 08 Dec 2026 17:58:05 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Tue, 08 Dec 2026 17:58:05 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Tue, 08 Dec 2026 17:58:05 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:5e2184c49fd11fb0f91bb1ec78f46ec00e714c3308a7bc1f9916aef807826e46`  
		Last Modified: Mon, 07 Dec 2026 10:20:05 GMT  
		Size: 35.0 MB (35000960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d5531141e19e32673ab79e915bbad8cbfa668ec1c8a45859b34a64a5481cd79`  
		Last Modified: Tue, 08 Dec 2026 17:58:36 GMT  
		Size: 86.5 MB (86496271 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74a4c395903e612ba86368868904386c1c883109df9956fe7fdd17a31661fd66`  
		Last Modified: Tue, 08 Dec 2026 17:58:32 GMT  
		Size: 10.1 KB (10074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:788331ea1131d370a22cab74fb2793eb97d6b512fecb0212c1d0036a016297a6`  
		Last Modified: Tue, 08 Dec 2026 17:58:43 GMT  
		Size: 494.5 MB (494541526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-enterprise-ubi10` - unknown; unknown

```console
$ docker pull neo4j@sha256:4e99312333ba4202a61f6110730062c3d81f929188f1b45df282eed0c1f43835
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (1980247 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82f093051b3d58db028aa2ab11f9eb64288982a8fbf537dadab36dbc5886920c`

```dockerfile
```

-	Layers:
	-	`sha256:12a8af960de2b87b3bfaa147e7b4438207426c432ab47760711c9c47e7ae2702`  
		Last Modified: Tue, 08 Dec 2026 17:58:32 GMT  
		Size: 2.0 MB (1960194 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02c989d83c67604b1f8e1a462fb936e7f7cba66d5f13b975052d1adb74acb2fc`  
		Last Modified: Tue, 08 Dec 2026 17:58:32 GMT  
		Size: 20.1 KB (20053 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:5-enterprise-ubi10` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:949e7c392f3e741481068ca6b11a4b2f42031d8a338270513c45ee53b21aff03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **613.1 MB (613082372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a547278a04e5dcfdb61a12affe9a5912aaa00a1bc0ae798658ad6d258f970d4c`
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
# Tue, 08 Dec 2026 17:57:54 GMT
RUN set -eux;     arch="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${arch}" in         'x86_64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini";             tini_sha="93dcc18adc78c65a028a84799ecf8ad40c936fdfc5f2a57b1acda5a8117fa82c";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-x86_64";             suexec_sha="675e7b454ad96e7631029f0b71c9ad5a6c23b553a8952ed528de1e591ca7cef0";             ;;         'aarch64')             tini_url="https://github.com/krallin/tini/releases/download/v0.19.0/tini-arm64";             tini_sha="07952557df20bfd2a95f9bef198b445e006171969499a1d361bd9e6f8e5e0e81";             suexec_url="https://github.com/ncopa/su-exec/releases/download/v0.3/su-exec-static-v0.3-arm64";             suexec_sha="a08773d4af76a30371f8d1c93e86e8ac2b0379c9e75dce9d694c5059b0544909";             ;;         *) echo >&2 "Neo4j does not currently have a docker image for architecture $arch"; exit 1 ;;     esac;     microdnf install -y --nodocs         findutils         gnupg         gzip         hostname         java-21-openjdk-headless         jq         procps         tar         wget         which;     wget -q ${tini_url} -O /usr/bin/tini;     wget -q ${tini_url}.asc -O tini.asc;     echo "${tini_sha}"  /usr/bin/tini | sha256sum -c --strict --quiet;     chmod a+x /usr/bin/tini;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys         595E85A6B1B4779EA4DAAEC70B588DFF0527A9B7         B42F6819007F00F88E364FD4036A9C25BF357DD4;     gpg --batch --verify tini.asc /usr/bin/tini;     wget -q ${suexec_url} -O /usr/bin/su-exec;     echo "${suexec_sha}" /usr/bin/su-exec | sha256sum -c;     chmod +x /usr/bin/su-exec;     gpgconf --kill all;     rm -rf "$GNUPGHOME" /tini.asc;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 17:57:54 GMT
ENV NEO4J_SHA256=d2e8b15cee658e0064952b9307c597179dee934692109f7f1d9e1fc440fa9d9a NEO4J_TARBALL=neo4j-enterprise-5.26.34-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Tue, 08 Dec 2026 17:57:54 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.34-unix.tar.gz
# Tue, 08 Dec 2026 17:57:54 GMT
COPY ./local-package/* /startup/ # buildkit
# Tue, 08 Dec 2026 17:58:04 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.34-unix.tar.gz
RUN set -eux;     groupadd --gid 7474 --system neo4j && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j;     curl --fail --silent --show-error --location --remote-name ${NEO4J_URI};     echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet;     tar --extract --file ${NEO4J_TARBALL} --directory /var/lib;     mv /var/lib/neo4j-* "${NEO4J_HOME}";     rm ${NEO4J_TARBALL};     sed -i 's/Package Type:.*/Package Type: docker ubi10/' $NEO4J_HOME/packaging_info;     mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report;     mv "${NEO4J_HOME}"/data /data;     mv "${NEO4J_HOME}"/logs /logs;     chown -R neo4j:neo4j /data;     chmod -R 777 /data;     chown -R neo4j:neo4j /logs;     chmod -R 777 /logs;     chown -R neo4j:neo4j "${NEO4J_HOME}";     chmod -R 777 "${NEO4J_HOME}";     chmod -R 755 "${NEO4J_HOME}/bin";     ln -s /data "${NEO4J_HOME}"/data;     ln -s /logs "${NEO4J_HOME}"/logs # buildkit
# Tue, 08 Dec 2026 17:58:04 GMT
ENV PATH=/var/lib/neo4j/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 17:58:04 GMT
WORKDIR /var/lib/neo4j
# Tue, 08 Dec 2026 17:58:04 GMT
VOLUME [/data /logs]
# Tue, 08 Dec 2026 17:58:04 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Tue, 08 Dec 2026 17:58:04 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Tue, 08 Dec 2026 17:58:04 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:e41fcb3fb570511550f83a65981cfbbf5114048bcda8cacd52f3a069f2677cf1`  
		Last Modified: Mon, 07 Dec 2026 10:20:09 GMT  
		Size: 33.1 MB (33113723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6e16e23456843a144f896ab948155f066b41af2054b27a9b64b51e77e53894b`  
		Last Modified: Tue, 08 Dec 2026 17:58:37 GMT  
		Size: 85.4 MB (85417006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfe5e94e091211bfa70a9cbd2adc30c50ea8fa0136acd0140c861fc6b2c53bcf`  
		Last Modified: Tue, 08 Dec 2026 17:58:34 GMT  
		Size: 10.1 KB (10076 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12254d9eccc8cadcc8312a415dd9e8f39e3d62d2cb49fbfcbe3566638dda7d18`  
		Last Modified: Tue, 08 Dec 2026 17:58:44 GMT  
		Size: 494.5 MB (494541535 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-enterprise-ubi10` - unknown; unknown

```console
$ docker pull neo4j@sha256:785b0adf34788cef2b3dd39bf62a3d0de0afe890aca0c5955a22a79d26609949
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (1979594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e82647090555df3fdb108a34a68c3435941a973d051aa7ef96d654043c92b136`

```dockerfile
```

-	Layers:
	-	`sha256:10fd89f6cf4742b93d96e96bbab19c203630fdf3be8a2161f889b088fa9dfcc5`  
		Last Modified: Tue, 08 Dec 2026 17:58:34 GMT  
		Size: 2.0 MB (1959441 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94476960356d900462f392dc1656bb23e83ac9cf45234ab441df506f511ac3f3`  
		Last Modified: Tue, 08 Dec 2026 17:58:34 GMT  
		Size: 20.2 KB (20153 bytes)  
		MIME: application/vnd.in-toto+json
