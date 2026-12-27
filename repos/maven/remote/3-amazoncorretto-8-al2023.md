## `maven:3-amazoncorretto-8-al2023`

```console
$ docker pull maven@sha256:a3c6019bbf25a822c523dcdeb2e44112c518ae63a7d9d242ea100cdbcd6b769e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-al2023` - linux; amd64

```console
$ docker pull maven@sha256:4db9ac96e0588e3b0361dbbd337068faf97958763dedb927f14b7de3c77b3180
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **373.1 MB (373099459 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:495e881c00f5b7a6c7f883609331ea0c6e55deff0081b541fbb60c007f5bf702`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:29 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:20:29 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:20:29 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Sun, 27 Dec 2026 00:14:13 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sun, 27 Dec 2026 00:14:15 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:14:15 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:14:15 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:14:15 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:14:15 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:14:15 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:14:15 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:14:15 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:14:15 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:14:15 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:14:15 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:14:15 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:14:15 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff7621e2dc03606ae2ed6ccccf783f44d4f652b65ff8c189dd72dea6d52240ba`  
		Last Modified: Sat, 26 Dec 2026 23:21:09 GMT  
		Size: 118.1 MB (118127606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8eb95aa405e0a92ac7a86bf15f5bf2751f88dba194d0808ffa8a5237e53cede`  
		Last Modified: Sun, 27 Dec 2026 00:14:58 GMT  
		Size: 177.4 MB (177417493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72e3cb60dd2389de8d88ba4076fb6470ff63f0b872a9cec7c856555d2e386291`  
		Last Modified: Sun, 27 Dec 2026 00:14:55 GMT  
		Size: 13.5 MB (13503685 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff2e723311af03bb84192c403761ede2e7af780a97f120c3c2e43d89b5246f7`  
		Last Modified: Sun, 27 Dec 2026 00:14:55 GMT  
		Size: 9.4 MB (9401486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c07c9240d38b720d01250c611db4c17431787f7ca76b0696ad0d795ad85a336`  
		Last Modified: Sun, 27 Dec 2026 00:14:54 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad89183339def83979a9881bd8ceb68cb273b1399beb64c78c1b906e8aa1c11e`  
		Last Modified: Sun, 27 Dec 2026 00:14:55 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:c26fe5a77f07454716bf7c8a1c3c004b7931d000dfc68669af95346d5f974064
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6745614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4afa2f1e8b995548be1718ed37d4ca0b21b5107220da27c07a0e9211f4827d3`

```dockerfile
```

-	Layers:
	-	`sha256:db65d1ec1b8161603d17ad44dffd9017e2d7c1e9829d17a7b46ad18241fd73d5`  
		Last Modified: Sun, 27 Dec 2026 00:14:55 GMT  
		Size: 6.7 MB (6728326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a4d4a3cc17aec5ac5ff273b74468fb770eecaf5ea3ecf1d2befe29531318e6e`  
		Last Modified: Sun, 27 Dec 2026 00:14:54 GMT  
		Size: 17.3 KB (17288 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:3a2ee816f6f6812a89ade626218f5c3bdf8681c599e82969beb15b59972cffa1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.8 MB (369750280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28a738112168f00b1929f43b0557bf51ff2c65848314ba7cf81fa7710740c4e4`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:02 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:27:02 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:27:02 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Sun, 27 Dec 2026 00:14:28 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sun, 27 Dec 2026 00:14:30 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:14:30 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:14:30 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:14:30 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:14:30 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:14:30 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:14:30 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:14:30 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:14:30 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:14:30 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:14:30 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:14:30 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:14:30 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53a73b3445eef2d8efa437ef0549995db111afdc7f579f50dcfacef45d00be3e`  
		Last Modified: Sat, 26 Dec 2026 23:27:47 GMT  
		Size: 118.0 MB (118013221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff689773c20b9bd0d348c87c04564f535add591575a5f2e023e48c5107291574`  
		Last Modified: Sun, 27 Dec 2026 00:15:19 GMT  
		Size: 175.1 MB (175074420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc782f778a6f9b06a15dc1de4aefe4e07b4089a2e94d4e1f86b16555a8a37d1a`  
		Last Modified: Sun, 27 Dec 2026 00:15:15 GMT  
		Size: 13.7 MB (13748504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:383eb0c6e28c6e4606f3e9882f9ce1dc6a109a31afecfd902e5075a1df87d4ff`  
		Last Modified: Sun, 27 Dec 2026 00:15:15 GMT  
		Size: 9.4 MB (9401472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49505fe9d111c87331b88ab9c31131f053f382d434e48a3f8b45bfd7627c98b7`  
		Last Modified: Sun, 27 Dec 2026 00:15:14 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3f711e00e5cc6183bc67a29abb0430d61a1d7181c64a72efe7bac909c43228a`  
		Last Modified: Sun, 27 Dec 2026 00:15:16 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:c6a760543df65df4e76476d5678857321e1a54252944fdeaa278ca74d09720a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6746089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2b60f3b00a983225e2532ee2c7e900991b179bffba95090bbea1ffa7ddd99f6`

```dockerfile
```

-	Layers:
	-	`sha256:fb8b9e9e729e54960682b897c61df99ef82520761e172f31c620514340126885`  
		Last Modified: Sun, 27 Dec 2026 00:15:15 GMT  
		Size: 6.7 MB (6728616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08b8dba41108ac6da6d35088a86c3088de103eb6c56ccfaa00265a54bb2bbd53`  
		Last Modified: Sun, 27 Dec 2026 00:15:14 GMT  
		Size: 17.5 KB (17473 bytes)  
		MIME: application/vnd.in-toto+json
