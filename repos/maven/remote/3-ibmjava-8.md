## `maven:3-ibmjava-8`

```console
$ docker pull maven@sha256:ca7706acb42ea62ac0801c750083bc579e199f751d184977c2dc0e4aa28ce2b1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `maven:3-ibmjava-8` - linux; amd64

```console
$ docker pull maven@sha256:77d0fa188ae96124e2f7feffe83b843c2570e52b59516e11385ff2e0ee1183f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.2 MB (218161902 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48314caf5c08711ff6bade7258cae59d9ab9527dd17c3c39848696a9384c63d5`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 19:55:07 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Mon, 14 Dec 2026 19:55:07 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 19:55:07 GMT
ENV JAVA_VERSION=8.0.8.76
# Mon, 14 Dec 2026 19:55:59 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='fbd9e50f46e3dd51374fa55394ef6e46469a57a2700a73056ba134a3fe6a1348';          YML_FILE='8.0/sdk/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='76c3ec1437c5362e44f2ba33745fcb3309b2c18fbdf5b838a6db4d50f7124495';          YML_FILE='8.0/sdk/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='b123a5b81896cad28071beb422f3f7d467a9a403097db4525187c2020063b9ee';          YML_FILE='8.0/sdk/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Mon, 14 Dec 2026 19:55:59 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
# Mon, 14 Dec 2026 20:10:41 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 20:10:41 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 14 Dec 2026 20:10:41 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 14 Dec 2026 20:10:41 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 14 Dec 2026 20:10:41 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 14 Dec 2026 20:10:41 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 14 Dec 2026 20:10:41 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 14 Dec 2026 20:10:41 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 14 Dec 2026 20:10:41 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 14 Dec 2026 20:10:41 GMT
ARG USER_HOME_DIR=/root
# Mon, 14 Dec 2026 20:10:41 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 14 Dec 2026 20:10:41 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 14 Dec 2026 20:10:41 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b2e3a48c794932b188ee54a6eb2e5ab81cd08edcddeee1e1c33590cff62fec2`  
		Last Modified: Mon, 14 Dec 2026 19:56:15 GMT  
		Size: 1.4 MB (1388741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52cc9548ec55e0ce8805bec6a8d8e805875aa162347c9af2c313a89a7a9e5ec6`  
		Last Modified: Mon, 14 Dec 2026 19:56:20 GMT  
		Size: 174.2 MB (174227776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ba599486f720738af0c1b65eea3e3a1a4c16e54720b48de789a4409052d24be`  
		Last Modified: Mon, 14 Dec 2026 20:10:51 GMT  
		Size: 3.1 MB (3123283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bc3f50dc713ca5f97959b2ddd4c41af0ebdde00a4ea11b52a389d9b39d8592e`  
		Last Modified: Mon, 14 Dec 2026 20:10:51 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b7abfa06958d1e87385076d6b9baf0e3be982ca278bad418f1226307ad88acf`  
		Last Modified: Mon, 14 Dec 2026 20:10:51 GMT  
		Size: 853.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5db9c45cd3e365744d41f7a6f41fd2664250ea5af00e9d097eccf9e9f87b6f0d`  
		Last Modified: Mon, 14 Dec 2026 20:10:51 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibmjava-8` - unknown; unknown

```console
$ docker pull maven@sha256:804b9aae7f58968ca6664fb4fbc59968fa9c24408024a923d4991637eeb1a188
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3272963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba5ace095127023e04dbfb844127255a7356a47803a38908b58118b668b43efc`

```dockerfile
```

-	Layers:
	-	`sha256:6d2a903d597e0520b77050a798751f1a952250a7dd1b88369f2ba762df4d8ec7`  
		Last Modified: Mon, 14 Dec 2026 20:10:51 GMT  
		Size: 3.3 MB (3256180 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3a3b55513364fde0be04d2fae8b21fb7de3f330b90632438f7c7ab6aba5b9a4`  
		Last Modified: Mon, 14 Dec 2026 20:10:51 GMT  
		Size: 16.8 KB (16783 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-ibmjava-8` - linux; ppc64le

```console
$ docker pull maven@sha256:760243d82fffbaef6682410bbc410c911b1bdf6c007d8ed82d61a3827ba5d4c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.8 MB (224808951 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ee4dcbc373b784c6c113c3cda45d220897e411d4d8403b82a915e3f56d0628b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Tue, 17 Nov 2026 09:20:22 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:20:22 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:20:22 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:25 GMT
ADD file:864e29ad8b1d92dce321e0401fe4ef4bbac836267e9967e73cb6394dc831cccb in / 
# Tue, 17 Nov 2026 09:20:26 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 19:55:11 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Mon, 14 Dec 2026 19:55:11 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 19:55:11 GMT
ENV JAVA_VERSION=8.0.8.76
# Mon, 14 Dec 2026 19:56:57 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='fbd9e50f46e3dd51374fa55394ef6e46469a57a2700a73056ba134a3fe6a1348';          YML_FILE='8.0/sdk/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='76c3ec1437c5362e44f2ba33745fcb3309b2c18fbdf5b838a6db4d50f7124495';          YML_FILE='8.0/sdk/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='b123a5b81896cad28071beb422f3f7d467a9a403097db4525187c2020063b9ee';          YML_FILE='8.0/sdk/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Mon, 14 Dec 2026 19:56:57 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
# Mon, 14 Dec 2026 20:10:06 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 20:10:06 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 14 Dec 2026 20:10:06 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 14 Dec 2026 20:10:06 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 14 Dec 2026 20:10:06 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 14 Dec 2026 20:10:06 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 14 Dec 2026 20:10:06 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 14 Dec 2026 20:10:06 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 14 Dec 2026 20:10:07 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 14 Dec 2026 20:10:07 GMT
ARG USER_HOME_DIR=/root
# Mon, 14 Dec 2026 20:10:07 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 14 Dec 2026 20:10:07 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 14 Dec 2026 20:10:07 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b48a33baebe13e2819e3924b6f179bf6567a8cecac29e58653a740b392a4e16`  
		Last Modified: Mon, 14 Dec 2026 19:55:54 GMT  
		Size: 1.5 MB (1475560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f5c7ec7b5128e5e51829205ded2142bf728cc3019facde165e6052fc53a3122`  
		Last Modified: Mon, 14 Dec 2026 19:57:34 GMT  
		Size: 175.0 MB (175025811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e691fb95c44efd2f2f362dc4180fb5521e8c25af30d243741b5a2fcfb6170fe`  
		Last Modified: Mon, 14 Dec 2026 20:10:26 GMT  
		Size: 3.9 MB (3933638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13ee59cb093b0e134a6b1ba5e5604f65d05e40166bc991106bef1e5a4d194e71`  
		Last Modified: Mon, 14 Dec 2026 20:10:26 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5131e8af5be8d3ec15a1554537f6c3c1fdc8ab70b9a6c89ecafd0114513b6d37`  
		Last Modified: Mon, 14 Dec 2026 20:10:25 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f754a8c0f06ad330b51c466c93f416eb44f680aabfcef254d7345d05c2e5f3d0`  
		Last Modified: Mon, 14 Dec 2026 20:10:25 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibmjava-8` - unknown; unknown

```console
$ docker pull maven@sha256:251930d6af41f25960c94e61b8c45d2b2a338f833ec6ef6060ec28e58ab0f1f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3259148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c1cb0510a21945c277e760383cb565b1bee0102ccc4ad3c56bbaa3af65e2916`

```dockerfile
```

-	Layers:
	-	`sha256:336a14bc26ffeea49087f705d2fe0b6b6ca253098fb6d09c803c2d5d74d0c3d4`  
		Last Modified: Mon, 14 Dec 2026 20:10:26 GMT  
		Size: 3.2 MB (3242291 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a6465daed2b9469a426b194202750c187c2564aab56a66e9c5ec6b72cae4416`  
		Last Modified: Mon, 14 Dec 2026 20:10:25 GMT  
		Size: 16.9 KB (16857 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-ibmjava-8` - linux; s390x

```console
$ docker pull maven@sha256:1e4449087ae3041e6d3aac3b235beccfd4a1dabc57c5cb1955208f6d0604463a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.2 MB (211153092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5b3a91de65d2d077b28aab1df2c27b42ae0006f938ad938273ff7279791bd64`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:34 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:34 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:35 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:36 GMT
ADD file:a83bdb195516c0bca280c16e544e4f0bdf6a82e6b162e8d9b57202bce79791b7 in / 
# Tue, 17 Nov 2026 09:18:36 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 19:55:34 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Mon, 14 Dec 2026 19:55:34 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 19:55:34 GMT
ENV JAVA_VERSION=8.0.8.76
# Mon, 14 Dec 2026 19:56:33 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='fbd9e50f46e3dd51374fa55394ef6e46469a57a2700a73056ba134a3fe6a1348';          YML_FILE='8.0/sdk/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='76c3ec1437c5362e44f2ba33745fcb3309b2c18fbdf5b838a6db4d50f7124495';          YML_FILE='8.0/sdk/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='b123a5b81896cad28071beb422f3f7d467a9a403097db4525187c2020063b9ee';          YML_FILE='8.0/sdk/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Mon, 14 Dec 2026 19:56:33 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
# Mon, 14 Dec 2026 20:11:26 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 20:11:27 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 14 Dec 2026 20:11:27 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 14 Dec 2026 20:11:27 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 14 Dec 2026 20:11:27 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 14 Dec 2026 20:11:27 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 14 Dec 2026 20:11:27 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 14 Dec 2026 20:11:28 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 14 Dec 2026 20:11:29 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 14 Dec 2026 20:11:29 GMT
ARG USER_HOME_DIR=/root
# Mon, 14 Dec 2026 20:11:29 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 14 Dec 2026 20:11:29 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 14 Dec 2026 20:11:29 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:0210d82c56b8b437087f28e0731e9e1fcb3ad03a1ea704993d475df7f4fc3a8d`  
		Last Modified: Tue, 17 Nov 2026 10:29:39 GMT  
		Size: 28.5 MB (28539018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24dc60da0c1bd51eb96d2071803451a4c903eb21552a04dda5e58da313cf1dfe`  
		Last Modified: Mon, 14 Dec 2026 19:56:32 GMT  
		Size: 1.4 MB (1394446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698e08a6c0e094344692ebc794894563df3ed565a69c2cd4a39ec9e2b683f1c2`  
		Last Modified: Mon, 14 Dec 2026 19:57:35 GMT  
		Size: 168.8 MB (168802039 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbfa2e14481c61663501021c6caa4253215f39964c9c32b871a575dbb0683bb0`  
		Last Modified: Mon, 14 Dec 2026 20:12:05 GMT  
		Size: 3.1 MB (3065301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c8b7566f85824863869574e53a9b6bce83941d8b2b61ff52426186ad59c476`  
		Last Modified: Mon, 14 Dec 2026 20:12:05 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:674855539c9cfbbfdd3e5eed17abaa891b6424328456c98362e120c6b315e926`  
		Last Modified: Mon, 14 Dec 2026 20:12:05 GMT  
		Size: 855.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3169cdada02a84eb62395222fcd008c178c8aa9dc9b0a4d815053b1fe9e032bb`  
		Last Modified: Mon, 14 Dec 2026 20:12:05 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibmjava-8` - unknown; unknown

```console
$ docker pull maven@sha256:3a37a6b3efb4155bd18e9481a6f78abb9b91fd6cb92668e8e0161302f5e32382
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2946249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa222ac5420062ec6a251198ab32f3d36ef427d1dbd2d0560f9c4f6904064b95`

```dockerfile
```

-	Layers:
	-	`sha256:93f4bd458163da374a8144c8a0626a6fbc7baa6db6ab3195e44ff8c21931aad5`  
		Last Modified: Mon, 14 Dec 2026 20:12:05 GMT  
		Size: 2.9 MB (2929466 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b56fbd6cb3ce253b2afdbc58b1ddff99d29a5e557b9c7fa03185bd672091404e`  
		Last Modified: Mon, 14 Dec 2026 20:12:04 GMT  
		Size: 16.8 KB (16783 bytes)  
		MIME: application/vnd.in-toto+json
