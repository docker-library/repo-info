## `maven:3-amazoncorretto-17-al2023`

```console
$ docker pull maven@sha256:eac93ab645128cce2b0b579f9dce8b3758ee81cb2c16d5feb71a685debfd750d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-al2023` - linux; amd64

```console
$ docker pull maven@sha256:f6d909a56383cd2ac0f283f7e43e7cb048232606b2f0c40f1c6f5a21bb4f406f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **409.1 MB (409134183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6563548fd71a10b95fa606d1fc6ef023aefae146474cd1de6d2df972a9988e4e`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:44 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:44 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:09:44 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:09:44 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:44 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sat, 12 Dec 2026 00:21:35 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sat, 12 Dec 2026 00:21:37 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:21:37 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:21:37 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:21:37 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:21:37 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:21:37 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:21:37 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:21:37 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:21:37 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:21:37 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:21:37 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:21:37 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:21:37 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df1cc985549ff5e7a76f8c10760d2536c423a2cde091612c892ed3b18d6a3a99`  
		Last Modified: Sat, 12 Dec 2026 00:10:06 GMT  
		Size: 157.4 MB (157429002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d361efdd0e5cc56dd42774304ff2810d2c91a8529e62045ad7c32ffa691b20`  
		Last Modified: Sat, 12 Dec 2026 00:21:57 GMT  
		Size: 174.2 MB (174207507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8264cd831e46f51f172cbdcc76fa905b01759445c5aa169ce0ce3373b326543e`  
		Last Modified: Sat, 12 Dec 2026 00:21:54 GMT  
		Size: 13.5 MB (13521500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357c1a3470f6f81411e03b5707245a8d26b32148ea81a38a06a51d2b685e067b`  
		Last Modified: Sat, 12 Dec 2026 00:21:54 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ade6a8680c4293522ea4d0240347f15261328a3a6169d7c7ddc3647c8fd156`  
		Last Modified: Sat, 12 Dec 2026 00:21:53 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e55e0d5aa29ad49770880187040c71482e45a0f29e4b9e3098f84f5d335a3d3d`  
		Last Modified: Sat, 12 Dec 2026 00:21:54 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:eb411f757dee693ba5b5a3e8ff21a0407847d6ceb6b530757029321798e71dd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6263681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b34c5ce309402b56073d446cac94b79fd150576225b2906a4b50b9e38bfab81`

```dockerfile
```

-	Layers:
	-	`sha256:41f29f3391395f45a4100c965d5f7602a78134b5614bf9a66352afc9005f370c`  
		Last Modified: Sat, 12 Dec 2026 00:21:53 GMT  
		Size: 6.2 MB (6246382 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4122402b612899cc51e8fbdd83257cabc81bebbdddba3d43ffbdac096e294e05`  
		Last Modified: Sat, 12 Dec 2026 00:21:53 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:ed9ec00f73b370d4e3c663d87b25013380126db4ef2982b817a24dd273a7273f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.9 MB (404878997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2dfc867e1e736b44946d1aaf5abacbe372333d2147a0d06798198cce7d484fd7`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:35 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:35 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:35 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:35 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:35 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sat, 12 Dec 2026 00:22:36 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sat, 12 Dec 2026 00:22:38 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:22:38 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:22:38 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:38 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:38 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:22:38 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:22:38 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:22:38 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:22:38 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:22:38 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:22:38 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:22:38 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:22:38 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f173f0db59c2dad8f1f47bdbcb6171e8f58cf634f9c04e93a57ec956f0c35fb`  
		Last Modified: Sat, 12 Dec 2026 00:10:56 GMT  
		Size: 156.3 MB (156292818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c170e243febe42fe5d959d81fdee5b8b600ca68b36a985854b1fc9983c2715f1`  
		Last Modified: Sat, 12 Dec 2026 00:23:01 GMT  
		Size: 172.0 MB (171980955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1be4f2aa4ee17f2888ffc6460acd41c378768e52bb3efc2a3f362a086294ca3`  
		Last Modified: Sat, 12 Dec 2026 00:22:58 GMT  
		Size: 13.8 MB (13765141 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:208ff21635241f3b7b5a9cb49e8caa3334b97f1fbec52845d7f1a8c70e230449`  
		Last Modified: Sat, 12 Dec 2026 00:22:58 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d3ef5c5fc8289e8a31a752561f3cb547832038d53b1e82981089ea86c6ae83c`  
		Last Modified: Sat, 12 Dec 2026 00:22:57 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66d1a8cadf6a607a9726930294ed858582dd32aa3ce8cf63ecc0ce7ab2ab53e4`  
		Last Modified: Sat, 12 Dec 2026 00:22:58 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:6f639e8488ce6698f25022b92828c488e56e43da3720ec7334e602b774a6606d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6262832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26094467274c2b89ea1fcb1cae180b20240e9b2dfc989297938c7322e8c7b7a9`

```dockerfile
```

-	Layers:
	-	`sha256:9f3a25d0cbb6dd02386173145d08493e715a0c67bd04aa6799f698716e062b1f`  
		Last Modified: Sat, 12 Dec 2026 00:22:58 GMT  
		Size: 6.2 MB (6245349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:31ed40cb4d3dce4d5d476de9923d3057b754c1bf0e82786668da8beaa96dfa19`  
		Last Modified: Sat, 12 Dec 2026 00:22:57 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
