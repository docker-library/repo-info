## `maven:3-amazoncorretto-11-al2023`

```console
$ docker pull maven@sha256:282407eab4564ad2399a8626dae10f1cc69bfa7e4db441d759fbc364556948cd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-al2023` - linux; amd64

```console
$ docker pull maven@sha256:fe22468b54350c026564f7df69e099903b1a126c694bd58b44d761a8041c5e53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **407.0 MB (407007279 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc6f86ceedc1ff859093f74a88c4f40f656cece763a6441f0b3f425357ec83cf`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:29 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:29 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:29 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:29 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Thu, 17 Dec 2026 22:37:09 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 22:37:10 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:37:11 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:37:11 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:11 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:11 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:37:11 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:37:11 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:37:11 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:37:11 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:37:11 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:37:11 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:37:11 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:37:11 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c709a4d0a8d8f3e71daf26851b0d49cb71e238a946c5601d575c8df79fc3a474`  
		Last Modified: Thu, 17 Dec 2026 22:11:19 GMT  
		Size: 153.5 MB (153540321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b012107302d30e37cf46d290516566dbf02acae2a4b117f9ee3ed7ec5291c655`  
		Last Modified: Thu, 17 Dec 2026 22:37:53 GMT  
		Size: 175.9 MB (175888924 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdc4040f1a7df42c9512afbe780d988dc8aa6048c1635c46e2c0c024cfcf8a47`  
		Last Modified: Thu, 17 Dec 2026 22:37:50 GMT  
		Size: 13.5 MB (13527337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7f10fc255a5a839d60a8addb9141a1cb582eedef72d5d54c01ee8133fa5068e`  
		Last Modified: Thu, 17 Dec 2026 22:37:50 GMT  
		Size: 9.4 MB (9401480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:409ac6090f593c25f62a265468e357c15792928e81100245be8087f6f2b2ab7d`  
		Last Modified: Thu, 17 Dec 2026 22:37:49 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53e91c2aef00a68a67ada4a87094337c0d60f99e01ac3bee4e3e4f3b5fdb66d0`  
		Last Modified: Thu, 17 Dec 2026 22:37:50 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:d2ef756789c34bf91c355b6a6aed27e106b1069860e89ffffeb1ff4ac8c03e17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6376535 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccca31cfcab9fe2aa4857197ecb16d67b6ef58091fa9793829ba81b9802dc748`

```dockerfile
```

-	Layers:
	-	`sha256:8d33f8faf3a4f31558d244affe9de427a7473f64e6caa92bfced16eb28962ce3`  
		Last Modified: Thu, 17 Dec 2026 22:37:50 GMT  
		Size: 6.4 MB (6359236 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc8713e7c4e2bd091a55a23d5b339d00443711bbbd3d6f5d14163d754881e71f`  
		Last Modified: Thu, 17 Dec 2026 22:37:49 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:9d32f96906e59153af5371a781bbfb3ba9081355be9151d01879be94040e01e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **402.4 MB (402375138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2caeb030118e34faf5d1f3edda4142a0ddeea46b848641e31869b7293fee484`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:20 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:20 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:20 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:20 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Thu, 17 Dec 2026 22:37:14 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 22:37:16 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:37:16 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:37:16 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:16 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:16 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:37:16 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:37:16 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:37:16 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:37:16 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:37:16 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:37:16 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:37:16 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:37:16 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d40396548b7454d44b9dfc5e84e2e68823562b3226733d66052e1ecfd489990`  
		Last Modified: Thu, 17 Dec 2026 22:11:09 GMT  
		Size: 152.1 MB (152134324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47d1cddad9cf347ea60f6f18748a5bc8ff00dae3df8bc37cdc2673a333cc4bb8`  
		Last Modified: Thu, 17 Dec 2026 22:38:04 GMT  
		Size: 173.6 MB (173559351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d2c7c2a3d2a591837fa7627a581636c592eb5ecdbfd6f5af33c8dba6c7e62aa`  
		Last Modified: Thu, 17 Dec 2026 22:38:01 GMT  
		Size: 13.8 MB (13767759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2a8a6189a70c8ecf2191bc728a2b368c9d250f0ce42f287e98304ed9f45716`  
		Last Modified: Thu, 17 Dec 2026 22:38:01 GMT  
		Size: 9.4 MB (9401495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96d70838c4915a2586f2c087f3ee7bf8fae77b6a20a3e98eac289add95910e8e`  
		Last Modified: Thu, 17 Dec 2026 22:38:00 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcf44c9fb9969b3d3839a580dafe4914df3deeacd504bcb9025db321f9b36abe`  
		Last Modified: Thu, 17 Dec 2026 22:38:02 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:0109ac3b2790813ec711b6e9fad88d0b9a0d2c8eff3ea0a19d6beb9d35558463
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6376529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1167d1d52cbea19fd4e1cc1bd0e6d2a47beac6b0ffc5fe25b4230e057cd42a0`

```dockerfile
```

-	Layers:
	-	`sha256:ab83cddcdf4d4113b9ce04f2d042c9338703bafaefd70da23286aaae49fe3a00`  
		Last Modified: Thu, 17 Dec 2026 22:38:01 GMT  
		Size: 6.4 MB (6359046 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d2ceb8bbf56d0ba9941d66ebc1893b52c15776f1411c38f807a3b7190d1bcfb`  
		Last Modified: Thu, 17 Dec 2026 22:38:00 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
