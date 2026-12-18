## `maven:3-amazoncorretto-21-al2023`

```console
$ docker pull maven@sha256:f4b8761050882c5a4b252503f8ad834d53b9f8f4954da0ff21ff60ca5507f4f6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-al2023` - linux; amd64

```console
$ docker pull maven@sha256:c0b8037fbdd607c562e9e28eaeba2ece8ddfc180e4cbabdfba94012baf6b6e68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **424.2 MB (424207319 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b50f0d5aaa4ea5fbdd54ca049f45b1b1fd0e7f47f58d2ffdafaa837e8a243f08`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:44 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:44 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:44 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:44 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:44 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Thu, 17 Dec 2026 22:37:32 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 22:37:34 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:37:34 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:37:34 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:34 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:34 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:37:34 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:37:34 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:37:34 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:37:35 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:37:35 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:37:35 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:37:35 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:37:35 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21ca03323bab4afda39eb1a211622583665e8e097d6a12e46103083babe0f2d`  
		Last Modified: Thu, 17 Dec 2026 22:13:27 GMT  
		Size: 170.7 MB (170741425 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e672e36ee9b71ebddb4a5a70e51957351307162ab34c0add267c849d71db7b08`  
		Last Modified: Thu, 17 Dec 2026 22:38:19 GMT  
		Size: 175.9 MB (175891010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d450c3a2d47e1525130f0e20eae64321dab73af8d7d13e4d062114922681da35`  
		Last Modified: Thu, 17 Dec 2026 22:38:15 GMT  
		Size: 13.5 MB (13524185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886d7516acf505383c50bd67ec6ce27af01ea6076fedc27fbabf48c2fb30fde9`  
		Last Modified: Thu, 17 Dec 2026 22:38:15 GMT  
		Size: 9.4 MB (9401480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4dbbb77d245ba366c28c91ec73a11e106b1b05fdd3bf7c9dfaed05da0f93e0d8`  
		Last Modified: Thu, 17 Dec 2026 22:38:15 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45eec5d84a71a112f030f4f1b908276c742b8d299cd6a8b73ad6702ff7239581`  
		Last Modified: Thu, 17 Dec 2026 22:38:16 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:ba362d7c12ede2513624b050bf5f1aa0d818f022af11dab400a2a1489e8863df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6354282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2066c49b35a129db48808ea52923d7c79147807e4379f838c6bffe2a27ad04e2`

```dockerfile
```

-	Layers:
	-	`sha256:861e0b86e116048fd5f7f5857507ad65365bc44a872c4d64af22dfbe1c8b6fb2`  
		Last Modified: Thu, 17 Dec 2026 22:38:15 GMT  
		Size: 6.3 MB (6336983 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:36672e19219168f171dfce8627810dafe33bd7157dcfe1d2e8fdfdf855852995`  
		Last Modified: Thu, 17 Dec 2026 22:38:15 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:250226c86e2aa399f0071938bf768fb9c1823855cb66c252d917ce3073ee5ac3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **419.3 MB (419272037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17733a95f3333fa1748b3079081f8b33c20c1f9063fbf97175ab0c9a2f71ba41`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:48 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:48 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:48 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:48 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:48 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Thu, 17 Dec 2026 22:37:27 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 22:37:30 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:37:30 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:37:30 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:30 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:30 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:37:30 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:37:30 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:37:30 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:37:30 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:37:30 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:37:30 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:37:30 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:37:30 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2066f0ed232203f14f3ce3a05c822592c1dade6f4a2035d0fb600fff55a244e7`  
		Last Modified: Thu, 17 Dec 2026 22:13:36 GMT  
		Size: 169.0 MB (169031714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1bb9f848e049353cc14977a269463e0e850a05ca4447af97821a0048dc705cb`  
		Last Modified: Thu, 17 Dec 2026 22:38:17 GMT  
		Size: 173.6 MB (173558983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e358a13e762ca56f858f6f753259ce4d62832c50db40cb8fc06a5352e031522a`  
		Last Modified: Thu, 17 Dec 2026 22:38:14 GMT  
		Size: 13.8 MB (13767645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eaf28a4a68c2e693482511a1eb52305ab4ee659e302443abd537b11c555c8787`  
		Last Modified: Thu, 17 Dec 2026 22:38:14 GMT  
		Size: 9.4 MB (9401487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6c03d03e9e5232d2f86c7e18285cbb99d89ebd3c019dc7a6453cbb16394057c`  
		Last Modified: Thu, 17 Dec 2026 22:38:13 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee9925e1ab45f3bab567b427de6468d75878e2bb551524439109f1b7781d702d`  
		Last Modified: Thu, 17 Dec 2026 22:38:15 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:5230207806dfd0f0eb726e504f01741fe3e98d7a12791c828a2dd1d7a1f05bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6353435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11cd6f5c8b9ecd0552a31776249208d01ee22e179d140f05f9b9fde3769083ee`

```dockerfile
```

-	Layers:
	-	`sha256:8b14849086e5adb076b949f019a7099368a17d43464d6c55a6204a549df05a96`  
		Last Modified: Thu, 17 Dec 2026 22:38:14 GMT  
		Size: 6.3 MB (6335953 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b5985db08422ca12de422552a06b3e9a51006e8e47ab3fc8e21e78e3251dc64`  
		Last Modified: Thu, 17 Dec 2026 22:38:13 GMT  
		Size: 17.5 KB (17482 bytes)  
		MIME: application/vnd.in-toto+json
