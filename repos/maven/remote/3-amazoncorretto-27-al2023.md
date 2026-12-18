## `maven:3-amazoncorretto-27-al2023`

```console
$ docker pull maven@sha256:309bb3aa5f4ac45bac90bd5715fc0c7e44d67447654b982b7d05a3770a42a347
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-al2023` - linux; amd64

```console
$ docker pull maven@sha256:8f4479c891af0458c3b3a96c1734fb8737ba6124009cfb6eee00c4733dd7eb68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **442.8 MB (442792972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67f61645e948a2b7b9b6031552444c86ec56792f3ecd87334cf65d9ca6494753`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:58 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:13:58 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:13:58 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:58 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:58 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 17 Dec 2026 22:38:00 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:38:00 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:38:00 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:38:00 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:38:00 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:38:00 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:38:00 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:38:00 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:38:00 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:38:00 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:38:00 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:38:00 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:38:00 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:816c7f31803ce4101271be0e77fb56283bf4d6307a4699763b6296b7556eb9f4`  
		Last Modified: Thu, 17 Dec 2026 22:14:45 GMT  
		Size: 192.0 MB (192024779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d20311191cf9bb3998cab97201a4bd663c9befb212833f77b0902f5ea33ed59`  
		Last Modified: Thu, 17 Dec 2026 22:38:43 GMT  
		Size: 186.7 MB (186717498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d239fc1d6b2c655e26c8a5140b74fd14890425f9a023911ffa523b970f088cc`  
		Last Modified: Thu, 17 Dec 2026 22:38:40 GMT  
		Size: 9.4 MB (9401479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d9cffe66453af5d29f19fe3e2a67b789a7a6a3e37a3abdf37918582ec5a5c22`  
		Last Modified: Thu, 17 Dec 2026 22:38:39 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aef542c4b21a8ce4ce55270add785775c39d40ca77ec8906ed45a01a5d208470`  
		Last Modified: Thu, 17 Dec 2026 22:38:39 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:6ecb7dafcd5edec120c3b48cb70d2486ad47e4f4446500402e6bc2c2f8e0d8f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6319897 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:267031c6b06273d927faeaa6592e992c92748bd8211ee6141933bc1f4bdf1a77`

```dockerfile
```

-	Layers:
	-	`sha256:9f6fa2b62865e7e338e29041433ae10d31c35536f8273756c65795786ffdafdf`  
		Last Modified: Thu, 17 Dec 2026 22:38:40 GMT  
		Size: 6.3 MB (6303104 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de0c33e17c1cc36b89af5c73201fa8f1750200e1b4bcaa462110b35d77da2149`  
		Last Modified: Thu, 17 Dec 2026 22:38:39 GMT  
		Size: 16.8 KB (16793 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:82cf217f5e70b39ff5f7a49f0b6e973fb268dd54bb454c6af610665f1c18f2c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **437.7 MB (437736960 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:022b38bf1b5389db5c6fd6f48f6d2fdc7451ea342cf0e3fc0b5abfbc0c94e6fc`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:09 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:14:09 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:14:09 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:14:09 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:14:09 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:14:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 17 Dec 2026 22:38:35 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:38:35 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:38:35 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:38:35 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:38:35 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:38:35 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:38:35 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:38:35 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:38:35 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:38:35 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:38:35 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:38:35 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:38:35 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c49e07b1b42d3da9eec33d0c4782f09f0cae186d0c0c4e6698ae8ec23b3e08ff`  
		Last Modified: Thu, 17 Dec 2026 22:14:59 GMT  
		Size: 190.2 MB (190191437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67ce29873761eea3a5b4ed02f20c056fc6cc1c0508026d8e5d205474eefd25a4`  
		Last Modified: Thu, 17 Dec 2026 22:39:23 GMT  
		Size: 184.6 MB (184631821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2292b64271235d2676b52b18b77ec11dcbed96b0defe4613763b02aa50d86924`  
		Last Modified: Thu, 17 Dec 2026 22:39:20 GMT  
		Size: 9.4 MB (9401495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:140ff5a9e9cb3c60789bb628cc039c26902c0fad00d13c19ad464353ba0c77ba`  
		Last Modified: Thu, 17 Dec 2026 22:39:20 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36b7525ac3b487702de01aa195b8c77d1b6e8dccb411299b21f92afc07a32f7c`  
		Last Modified: Thu, 17 Dec 2026 22:39:19 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:5d8a11443430704de3c81e74d7f324e921971d0ac84d93bc484a282c52934e0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6319133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31bff0b3076fc4c2b5ab6a3ddd86d22ddb46ee7ac6bf8c2d2bb590b30d1e4da0`

```dockerfile
```

-	Layers:
	-	`sha256:aea2948f567155d0a63a5e7c2795d3ff593d89fd90819173fb564b12e0f07282`  
		Last Modified: Thu, 17 Dec 2026 22:39:20 GMT  
		Size: 6.3 MB (6302123 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d35d2af3685769a69302c91ca0c3b4858a26b0c3d3fcb2c5a4fe082c38f1faa9`  
		Last Modified: Thu, 17 Dec 2026 22:39:20 GMT  
		Size: 17.0 KB (17010 bytes)  
		MIME: application/vnd.in-toto+json
