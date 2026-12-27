## `maven:3-amazoncorretto-11-al2023`

```console
$ docker pull maven@sha256:c471ee338f44a0f412e61a46ca3d05f9f0de7eec1b8df8395b85ba3a7a2015ef
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-al2023` - linux; amd64

```console
$ docker pull maven@sha256:287226d20c8d58f9992112dc030f5dd41bc2da444adb1980a0df16807ecda79c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **408.5 MB (408542167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0aed19fa9590c1ab9a0611c009978c8e0eba2921189d57ce2e6947ecd9611577`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:58 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:20:58 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:20:58 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:20:58 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Sun, 27 Dec 2026 00:12:43 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sun, 27 Dec 2026 00:12:45 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:12:45 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:12:45 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:12:45 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:12:45 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:12:45 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:12:45 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:12:45 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:12:45 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:12:45 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:12:45 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:12:45 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:12:45 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5fbf7f369ab714a6253824326b92798bff48d1987777e0fa07747e4dcb4cb24`  
		Last Modified: Sat, 26 Dec 2026 23:21:40 GMT  
		Size: 153.5 MB (153540423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b415db9502cfd1f40aadb1fa39e1e018121f36e6131465b862e215ca9eb10b93`  
		Last Modified: Sun, 27 Dec 2026 00:13:28 GMT  
		Size: 177.4 MB (177425470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845febe8b946664b036be84b3ac740b095926d3833e21849094820689b64d1fa`  
		Last Modified: Sun, 27 Dec 2026 00:13:25 GMT  
		Size: 13.5 MB (13525590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ead3e7125cecf98a65e65efce9c5d8524474f006cdad6c7c309f5ea70249c45`  
		Last Modified: Sun, 27 Dec 2026 00:13:24 GMT  
		Size: 9.4 MB (9401496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d931ff384cb2dbf8d5b2cf986d05b2841bbf114b730a1c746af0dc328e6d3e88`  
		Last Modified: Sun, 27 Dec 2026 00:13:24 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4697a928bb875ee63e66995b6b8905473d79aabc90598d352a8ecfc4d0da4ca9`  
		Last Modified: Sun, 27 Dec 2026 00:13:25 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:68c5d355091b5875bc86a9a0e74fb9e19cd24aeea57af499fcf6d15679321b26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6376535 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e62acbf482ffe227029b6d978177094115a86363a5dd61005b96ebd2087d52`

```dockerfile
```

-	Layers:
	-	`sha256:e57cfe506808e2810663856733e694fda4997df8e270c99a8fc34929961f5bb0`  
		Last Modified: Sun, 27 Dec 2026 00:13:24 GMT  
		Size: 6.4 MB (6359236 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a13b4dab055ba86c2a85aebbc5019764a43913f204a20712aacf280cb8bc7e4`  
		Last Modified: Sun, 27 Dec 2026 00:13:24 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:d4c6ef73d0f0d73ba838caa5c2a4e74e6152b4c1f97f72bfe510da47a1c5f378
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **403.9 MB (403894490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:776aa039a05cec8b7bcdef477909f74367bf9513980968fde451daa15b21ca2c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:42 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:27:42 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:27:42 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:27:42 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Sun, 27 Dec 2026 00:12:41 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sun, 27 Dec 2026 00:12:43 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:12:44 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:12:44 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:12:44 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:12:44 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:12:44 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:12:44 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:12:44 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:12:44 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:12:44 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:12:44 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:12:44 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:12:44 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55608c3a3f1fc761a72d3eabdd5ad6c969b3a3dbeca5a41bd6f64562656e84d2`  
		Last Modified: Sat, 26 Dec 2026 23:28:29 GMT  
		Size: 152.1 MB (152133011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81dda4f6728f0d8a6b4e4b553dea3b87a8ad09c75e76016b6bef796d8ea25503`  
		Last Modified: Sun, 27 Dec 2026 00:13:31 GMT  
		Size: 175.1 MB (175082538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e7bad9c8d27acc688b409dc5e02ff515d8299dbfb17d9a6236ebbb3d16247a7`  
		Last Modified: Sun, 27 Dec 2026 00:13:28 GMT  
		Size: 13.8 MB (13764794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8904f19491bbb3afd05bb2401c4ac8d18c9c0f32882d56df695a04bf475c7cb2`  
		Last Modified: Sun, 27 Dec 2026 00:13:28 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89368b2d5e929403164f0ae9fae6cc93d93d7f7f0374f2fc1f2962dc71245dbb`  
		Last Modified: Sun, 27 Dec 2026 00:13:27 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31749e4b5b89df23b0f0020d39dd0bf9ea90ca8fae7c856e4c001949327f0707`  
		Last Modified: Sun, 27 Dec 2026 00:13:28 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:2675e04a11de77ff9ece7d7bb4a0ba430a357532b5173bb23e5df76e6a074628
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6376529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:953fd94e5bce073ae5e16188a5fc0afb3f0160a7fb6f01e7b55d5ba45ab52006`

```dockerfile
```

-	Layers:
	-	`sha256:42a77d62b73a4a1d6cb0e82e3cdd5983e10c1d5bd0c953063ee92ae795dc0f9a`  
		Last Modified: Sun, 27 Dec 2026 00:13:28 GMT  
		Size: 6.4 MB (6359046 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:917ba3f5fc3bf7822cf9c9ee7d01c0c4332b404fd13bc7f15aa91c3c6dc7c10a`  
		Last Modified: Sun, 27 Dec 2026 00:13:27 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
