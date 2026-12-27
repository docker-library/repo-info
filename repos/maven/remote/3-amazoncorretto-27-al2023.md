## `maven:3-amazoncorretto-27-al2023`

```console
$ docker pull maven@sha256:5777234efd84ff230ac13ed694af77ac069541259cbeedaec4645f4a2d801317
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-al2023` - linux; amd64

```console
$ docker pull maven@sha256:ecac7368ee31ee5a554064f3868b6b820c2032cf9b73918d5d48912897291c96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **444.3 MB (444317690 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98d97230c692aca2cd90734e7781b8e22fbe8f3c830c7b5c9438e375ffefcafd`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:24:38 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:24:38 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:24:38 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:24:38 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:24:38 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:24:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sun, 27 Dec 2026 00:14:13 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:14:13 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:14:13 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:14:13 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:14:13 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:14:13 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:14:13 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:14:13 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:14:13 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:14:13 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:14:13 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:14:13 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:14:13 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48329221872f71a4ed5e692e630887ed11cc6c1f4598d9b0d1e575a44674014a`  
		Last Modified: Sat, 26 Dec 2026 23:25:24 GMT  
		Size: 192.0 MB (192023616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:877b1f5651a173f85f52f9eb202cd547fbfd69e3f4a3d67be8e2ccd33d851628`  
		Last Modified: Sun, 27 Dec 2026 00:14:57 GMT  
		Size: 188.2 MB (188243400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f83d156cfab281fa2d78d3ce62519b791f3d2332c41c4ef6510d2ae70c580228`  
		Last Modified: Sun, 27 Dec 2026 00:14:53 GMT  
		Size: 9.4 MB (9401487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f76446579b2d93a1ac7983920b56abc89e526f80f9406eaf045dc17efd1d88bd`  
		Last Modified: Sun, 27 Dec 2026 00:14:53 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ecefb4c8b6c813f22264bb19f252b4604ae28086cb21f25142b0aaba3acb553`  
		Last Modified: Sun, 27 Dec 2026 00:14:52 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:c41ee690e69d1b7edb15aa3667ed3f489eaf1635e44cba9110a3dc06670879fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6319896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aca36f2e1002229e13ce5c1f66a3ed0b316c5ac490618051f0ca56fe34d31bd5`

```dockerfile
```

-	Layers:
	-	`sha256:6c74aaea91ba94d7ba6cecbb93eaf4e71f000fad40644177cf3d143d1a6ab671`  
		Last Modified: Sun, 27 Dec 2026 00:14:53 GMT  
		Size: 6.3 MB (6303104 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ebd6a1b369be301e3f06f422a11694d0e4d39e1104c233da842ab10f0583021d`  
		Last Modified: Sun, 27 Dec 2026 00:14:52 GMT  
		Size: 16.8 KB (16792 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:58001178e14633ff3ada59e2ef4bdd9b43781cc087649204db739ef43dfdeb0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **439.3 MB (439263541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7107a6c5f3b947816c9a90d9e0e2936b1b008aa6d1e7313b57d1cd2b252137bc`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:31:45 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:31:45 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:31:45 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:31:45 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:31:45 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:31:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sun, 27 Dec 2026 00:14:14 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:14:14 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:14:14 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:14:14 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:14:14 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:14:14 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:14:14 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:14:14 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:14:14 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:14:14 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:14:14 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:14:14 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:14:14 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ea879e417866ce7840f9c133b9e52f1f20d1e18e3d259a13a077d13c29ec0a5`  
		Last Modified: Sat, 26 Dec 2026 23:32:37 GMT  
		Size: 190.2 MB (190192629 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96a3647d370ee08135d721675dc5ff5c1d5d4c2ef150c9916e280bdf942e8fd9`  
		Last Modified: Sun, 27 Dec 2026 00:15:05 GMT  
		Size: 186.2 MB (186156776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:735e0aef4fbc6929c1739d14018e0ead30144486eec3a18ced67ab8983452ab1`  
		Last Modified: Sun, 27 Dec 2026 00:15:02 GMT  
		Size: 9.4 MB (9401472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2701294d655e4c16cd4e73eae8be2ee3ce1698a5e2566719d558f13e986a2453`  
		Last Modified: Sun, 27 Dec 2026 00:15:01 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3de80d119663f18888244f34f40f15d95abc236e57c2360bf9cd7ee3684ff5e9`  
		Last Modified: Sun, 27 Dec 2026 00:15:01 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:6def4acaae4b77ca59a4cea87d6f45bc9ba13cb8418ec1317738b0304226f806
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6319132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2e14a577ba1068e9616475b82d817c79cfe91afed793ae7201b39037280a7db`

```dockerfile
```

-	Layers:
	-	`sha256:cf816bf57e9d60e4d83a0338c70a0a677da23f181ad5af71cdf69c75214c86a0`  
		Last Modified: Sun, 27 Dec 2026 00:15:02 GMT  
		Size: 6.3 MB (6302123 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7798040f4f0809d7f0eb4449ec640526caeb38b85eef17cddc8fc6a49c73d821`  
		Last Modified: Sun, 27 Dec 2026 00:15:01 GMT  
		Size: 17.0 KB (17009 bytes)  
		MIME: application/vnd.in-toto+json
