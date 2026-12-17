## `maven:3-amazoncorretto-27-al2023`

```console
$ docker pull maven@sha256:2cd56db5f96568328af6dbd980eba9346d2b1548d752de4cbfdf57085f947404
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-al2023` - linux; amd64

```console
$ docker pull maven@sha256:80a4a12334c89bd88b0d0e9a6deb0bb0585a8d2f2ec53c2174ab607998423aed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.1 MB (441076095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73a7c4b9071ff9ae7be6a5a9e920c47734693a08092c90dfdb6586483d3b94ef`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:49 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:24:49 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:24:49 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:49 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 17 Dec 2026 02:13:32 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:13:32 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:13:32 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:32 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:32 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:13:32 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:13:32 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:13:32 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:13:32 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:13:32 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:13:32 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:13:32 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:13:32 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdff39bb4efe5bb8bde32be9524ccac04bf275c15f08d44e45006778fce8592b`  
		Last Modified: Wed, 16 Dec 2026 03:25:40 GMT  
		Size: 192.0 MB (192023770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e301dcb369907e24018af07780ef48a5f8fe73239569025eda49e24c141f2a56`  
		Last Modified: Thu, 17 Dec 2026 02:14:21 GMT  
		Size: 185.0 MB (185025917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b899520e05b9e53368c7b6f140a51a3b59c448370c3f7a0945ad64e7853d6e4`  
		Last Modified: Thu, 17 Dec 2026 02:14:17 GMT  
		Size: 9.4 MB (9401480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6483172c670880127db3fab92c1a85fd22a9048dbc4ec2371466cbd701ccf82c`  
		Last Modified: Thu, 17 Dec 2026 02:14:17 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf0f6ad91c943a99dbab47c1496ad289daa64d589593d28097c1a2e70b857e8f`  
		Last Modified: Thu, 17 Dec 2026 02:14:17 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:6c351f2a0d149a9be73428db016c2f11af8eb6fe3d36940fca5437da34b8528f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6319895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d3a3c9d57fde77d5886211a9ccf5ce266b6987c06124cb83cab40a1ecd2b6e9`

```dockerfile
```

-	Layers:
	-	`sha256:b7f61df2a42d989d1cfbb6cb95ccf1998f793562000a88a6971083f06b9f8afa`  
		Last Modified: Thu, 17 Dec 2026 02:14:17 GMT  
		Size: 6.3 MB (6303102 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:485e4c85c0898b321e59c04ad1dbadcb015ebe30dfc19b83c8727843ac4b933f`  
		Last Modified: Thu, 17 Dec 2026 02:14:17 GMT  
		Size: 16.8 KB (16793 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:b5313e2eec620452430aadbb636e897712e60ecc0974fa58662af184b43a7221
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **436.2 MB (436154881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c883a6815ac7afc4d8234c7e84f083cd7c0cfc67c201f451029c08938862edb0`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:54:02 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:54:02 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:54:02 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:54:02 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:54:02 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:54:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 17 Dec 2026 02:14:13 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:14:13 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:14:13 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:13 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:13 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:14:13 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:14:13 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:14:13 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:14:13 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:14:13 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:14:13 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:14:13 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:14:13 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eed60532bf2e48ce4617ea01888f7232e9ecf8868916a714121606af0e2f573`  
		Last Modified: Wed, 16 Dec 2026 03:54:54 GMT  
		Size: 190.2 MB (190190184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1149706135f8701ec142559b93f3b0d19c618341fbafe3fc0957a0e3bdb49fc6`  
		Last Modified: Thu, 17 Dec 2026 02:14:59 GMT  
		Size: 183.1 MB (183074377 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c32f782f496b5a43f6fe0fdd97f9706b08274a2a1d769d8ba44fbf17c6d194a`  
		Last Modified: Thu, 17 Dec 2026 02:14:55 GMT  
		Size: 9.4 MB (9401489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0be47e0b2a6bbd8a92b8cd49a519f0f51dc4de2b58561129f2590ebbe50d926`  
		Last Modified: Thu, 17 Dec 2026 02:14:55 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d47959a86d036ea8167f04889c38f50316165ad6ccb1da7fc18d5a2d4d28e62`  
		Last Modified: Thu, 17 Dec 2026 02:14:55 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:d163f3bb32334277355310ea7764d54106069d350edfc85e57e1b9426b91b67b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6319131 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:982ec5f892f64d0e251fc4eed3030263c101f02545c1d47b070c3f10b3ebdbac`

```dockerfile
```

-	Layers:
	-	`sha256:489b52b46898cc7547f2649b9cdbde95212453965ede560c7b82578100f3ddb7`  
		Last Modified: Thu, 17 Dec 2026 02:14:55 GMT  
		Size: 6.3 MB (6302121 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8275689812bd7fa1e1615d40067afde6a6b4efc5495c4db2a7008e2aa043986d`  
		Last Modified: Thu, 17 Dec 2026 02:14:55 GMT  
		Size: 17.0 KB (17010 bytes)  
		MIME: application/vnd.in-toto+json
