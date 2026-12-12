## `maven:3-amazoncorretto-21-al2023`

```console
$ docker pull maven@sha256:bcfd896a785c45e68a2d5722270b085ea7b62999ddd0fb43e791fbba76de259f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-al2023` - linux; amd64

```console
$ docker pull maven@sha256:2b8c770868d896e10904c0d24f4e265d9711dec0bf5ad92bc3b64ecf613d6cbf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **422.4 MB (422445391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0e9e31f5f89977d8c569c53be9d8788ccc666b047acd61370ee7f14c04ce122`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:28 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:10:28 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:10:28 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:28 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:28 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sat, 12 Dec 2026 00:21:37 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sat, 12 Dec 2026 00:21:39 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:21:39 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:21:39 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:21:39 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:21:39 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:21:39 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:21:39 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:21:39 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:21:39 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:21:39 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:21:39 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:21:39 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:21:39 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e573f6e7e9a981948e19c58c4e5c2f44fc0af6c916390cc22ccdc9603c09d6b`  
		Last Modified: Sat, 12 Dec 2026 00:10:51 GMT  
		Size: 170.7 MB (170740696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:057352a84e6fcda00719fb9e9a701d4afcae76051922fc9aa74622cac3353f00`  
		Last Modified: Sat, 12 Dec 2026 00:21:59 GMT  
		Size: 174.2 MB (174207654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e196c49f41da47f0fd5e36b7aae7c0b687c51dc9b657663c7e31810742cf1c`  
		Last Modified: Sat, 12 Dec 2026 00:21:56 GMT  
		Size: 13.5 MB (13520864 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44fccc290f11fb40adb7e4d4bbe1a782f2238dfad518476fc026d586ac05ba8a`  
		Last Modified: Sat, 12 Dec 2026 00:21:55 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11ca8d216247c26f37c16018713190b64e42bef35518c43496924bf5c18d46d4`  
		Last Modified: Sat, 12 Dec 2026 00:21:55 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17628ac3582b10c1b393c3541c86ebd00dd358c1b7de3382b574ad5e6de345b6`  
		Last Modified: Sat, 12 Dec 2026 00:21:56 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:574f925fd01e1b728102ba76e96b317bbdf6c80057dfa54aa0fde9e9a49a356a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6266107 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9235753097da6e950d5da02410d3f14e5e3dafffe96a4a0730e172f44de9b1e2`

```dockerfile
```

-	Layers:
	-	`sha256:d861a85e64bab6a6f8119f9b736df4103a7a1a8e8c7fe3822428b03fe03ee1d7`  
		Last Modified: Sat, 12 Dec 2026 00:21:55 GMT  
		Size: 6.2 MB (6248808 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:81efd4a69e91fa8839543384b3c498cb0d4eb4da68264b52086af86e74630e0b`  
		Last Modified: Sat, 12 Dec 2026 00:21:55 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:19f7922c2f1a79ce70e13563ddb8d011e147a05386d9588e309e25a219d3276c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **417.6 MB (417618333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aae86f883f1326586449efaf6a3c179b4e1b3ff55d633de32b69300ca3815a24`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:26 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:11:26 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:11:26 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:26 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:26 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sat, 12 Dec 2026 00:22:30 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sat, 12 Dec 2026 00:22:32 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:22:33 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:22:33 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:33 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:33 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:22:33 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:22:33 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:22:33 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:22:33 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:22:33 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:22:33 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:22:33 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:22:33 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e64d90be2ba9dcf05530142a57dc02a22e7d3715209d241a69b2a4c78c56372e`  
		Last Modified: Sat, 12 Dec 2026 00:11:49 GMT  
		Size: 169.0 MB (169032928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9158eb7919d44296d3445d117903db622be652fc02827d1f356f638416ea889`  
		Last Modified: Sat, 12 Dec 2026 00:22:56 GMT  
		Size: 172.0 MB (171980959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53ca526d9868000807489c5d39966eec0a13399378e0bd2a24e945d4c26f5825`  
		Last Modified: Sat, 12 Dec 2026 00:22:53 GMT  
		Size: 13.8 MB (13764365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b276a5b6d7c785a862d3075832df7d0ccbd32f52887d34018dad6b7b85bd3a59`  
		Last Modified: Sat, 12 Dec 2026 00:22:53 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe2da5793af02ae5c75cea1604bf3b927902e514e682ad96a52c6a49ad2a80bf`  
		Last Modified: Sat, 12 Dec 2026 00:22:52 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a479042ffeb79b98972d03ce62686cdebfc3f44863b24cc8dca549d283cbf6b8`  
		Last Modified: Sat, 12 Dec 2026 00:22:53 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:e24ca68a7615272a7bae1cc18d98094d33d1dd4b00a19dbd0a96956b3ae9be35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6265261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62897cf71f94b2f79683dc55292e1ee432076479d46af18a13060079cf331134`

```dockerfile
```

-	Layers:
	-	`sha256:74a55901039249527ea2e30a9627f81ccf974fdd6eefae2a11983c4a1f1be728`  
		Last Modified: Sat, 12 Dec 2026 00:22:52 GMT  
		Size: 6.2 MB (6247778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dc2173b5bd0549a7e5154f59c0c771490949178d1f824d6a78ba9f8c4076eacd`  
		Last Modified: Sat, 12 Dec 2026 00:22:52 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
