## `maven:3-ibmjava-8`

```console
$ docker pull maven@sha256:4ee0f7734cd2255f454ee27d639c122fa8e3c9fb4e9ce19329841830a0482ea6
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
$ docker pull maven@sha256:df0c5d79fa241c7ff4f2b664f5fc8f4a38ea387e11812cfb792e1132bd55cf23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.0 MB (217969380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d253ab3edcecf8cdaa34d9742af3574101111a1db71ad3767ec9c80f61f8a97a`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:42:28 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Wed, 16 Dec 2026 02:42:28 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:42:28 GMT
ENV JAVA_VERSION=8.0.8.76
# Wed, 16 Dec 2026 02:44:28 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='fbd9e50f46e3dd51374fa55394ef6e46469a57a2700a73056ba134a3fe6a1348';          YML_FILE='8.0/sdk/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='76c3ec1437c5362e44f2ba33745fcb3309b2c18fbdf5b838a6db4d50f7124495';          YML_FILE='8.0/sdk/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='b123a5b81896cad28071beb422f3f7d467a9a403097db4525187c2020063b9ee';          YML_FILE='8.0/sdk/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Wed, 16 Dec 2026 02:44:28 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
# Wed, 16 Dec 2026 06:13:28 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:13:28 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:13:28 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:13:28 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:13:28 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:13:28 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:13:28 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:13:28 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:13:28 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:13:28 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:13:28 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:13:28 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:13:28 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:493599709b7723e08ad577ceb6ca024032c0804d6efb1ebbab6860965797ac22`  
		Last Modified: Wed, 16 Dec 2026 02:43:26 GMT  
		Size: 1.4 MB (1388791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb48ddc18e2593bd970602d84caefcaeb4b569463977c5e35a369b9909f682b3`  
		Last Modified: Wed, 16 Dec 2026 02:45:19 GMT  
		Size: 174.2 MB (174227752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d67c2d2ef333c36d2a54579d570db80ac0c4d929fda3c1a7465a2df1cfe3db7d`  
		Last Modified: Wed, 16 Dec 2026 06:14:02 GMT  
		Size: 3.1 MB (3123354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f05d5056a3b18899a2ff26df364109b92a5c5281ec96a6d6806f817b45e0591f`  
		Last Modified: Wed, 16 Dec 2026 06:14:02 GMT  
		Size: 9.4 MB (9351272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d5c6294dd13c40c12a5c60550bad99a74ff7691c517594494497b783126ff5`  
		Last Modified: Wed, 16 Dec 2026 06:14:01 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4301765e37de1df2cdb20e870edd2ce8149c6bdbde50c594829fdea6283bd623`  
		Last Modified: Wed, 16 Dec 2026 06:14:01 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibmjava-8` - unknown; unknown

```console
$ docker pull maven@sha256:7409c74dd62ffaddaa7a29a4916f6aee0196e8a2af02ef73990726db3f2c1ce0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3380225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6747fa17622705f8f7e5e97f00fd253ac1b5c48964da696acff3a02098cff8b4`

```dockerfile
```

-	Layers:
	-	`sha256:eac1dd2345ad8e8dd7e432d2956350fef1a4ba18ea0d2090610c12f9dbf37005`  
		Last Modified: Wed, 16 Dec 2026 06:14:02 GMT  
		Size: 3.4 MB (3363442 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88b1ca800e5ec05cdf328836de03fcedc9d2290819e1ed3c0b771074b8b8bc63`  
		Last Modified: Wed, 16 Dec 2026 06:14:01 GMT  
		Size: 16.8 KB (16783 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-ibmjava-8` - linux; ppc64le

```console
$ docker pull maven@sha256:e66b4d05391c08f83f92093c38d2321d43eba6fe9b7a371ceaccf939092e8be1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.6 MB (224618432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d5ef7be522712e82d6a9f66f5bcccd32eb097002bdbbc851324317f1898df15`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:46:40 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Wed, 16 Dec 2026 04:46:40 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:46:40 GMT
ENV JAVA_VERSION=8.0.8.76
# Wed, 16 Dec 2026 04:49:36 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='fbd9e50f46e3dd51374fa55394ef6e46469a57a2700a73056ba134a3fe6a1348';          YML_FILE='8.0/sdk/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='76c3ec1437c5362e44f2ba33745fcb3309b2c18fbdf5b838a6db4d50f7124495';          YML_FILE='8.0/sdk/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='b123a5b81896cad28071beb422f3f7d467a9a403097db4525187c2020063b9ee';          YML_FILE='8.0/sdk/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Wed, 16 Dec 2026 04:49:36 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
# Wed, 16 Dec 2026 15:18:11 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 15:18:11 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 15:18:11 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 15:18:11 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 15:18:11 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 15:18:11 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 15:18:11 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 15:18:11 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 15:18:12 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 15:18:12 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 15:18:12 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 15:18:12 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 15:18:12 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7adfa540a12d100e109ce0db8afd484f0d9aa651308e34ba5755d8b73648a1e6`  
		Last Modified: Wed, 16 Dec 2026 04:48:23 GMT  
		Size: 1.5 MB (1475861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5082765f99edcc1db0321e4d3c97cf3d536628ffd8c13db30744f8e1d350c651`  
		Last Modified: Wed, 16 Dec 2026 04:50:50 GMT  
		Size: 175.0 MB (175025838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a966eaff220db766da23a0212601c7f148cb78104741787fc741e9cfc9498bfc`  
		Last Modified: Wed, 16 Dec 2026 15:19:18 GMT  
		Size: 3.9 MB (3933474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdc428c055e2affb5f8a87e47dd87e72d2d2a7ddf68c923b8dd9fd95c7710a0a`  
		Last Modified: Wed, 16 Dec 2026 15:19:18 GMT  
		Size: 9.4 MB (9351261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7f3f617991b62214acd44631c7fee1d56bc6485cf56c1ba1c095e44d2b3aa2e`  
		Last Modified: Wed, 16 Dec 2026 15:19:18 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31d19bf056c23f21a8b8803484c73d2da3f08fc497d241595d0e18dd3b71e9ad`  
		Last Modified: Wed, 16 Dec 2026 15:19:18 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibmjava-8` - unknown; unknown

```console
$ docker pull maven@sha256:e5dfbdeb88a3a3d093e6f519f32e7a02699a5a48e5f9449f8c5088ffbc3c394e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3365996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddaca1208dadf92a2a16ac8f7cb2a2ab581d431f8673512e2485b090aeff2bc7`

```dockerfile
```

-	Layers:
	-	`sha256:72fb6f1056e2505be5c8e6983a989e5baa7f9063c78a1d1d13a972a559241934`  
		Last Modified: Wed, 16 Dec 2026 15:19:18 GMT  
		Size: 3.3 MB (3349139 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4ed6c7be41963c26cbadfb18ff15e20418ecc1f04e36058a32dd6d9e7b9f3cf`  
		Last Modified: Wed, 16 Dec 2026 15:19:18 GMT  
		Size: 16.9 KB (16857 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-ibmjava-8` - linux; s390x

```console
$ docker pull maven@sha256:ac0ce1da56663289a6a69a0e04cad715c6dcbca174c1c37cd6889e52852d832d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.0 MB (210961840 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a21cb0f9c53f47efd1fd0a4ec1decd8515b027646f66d62b73f14ec9103dbc1`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:48 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:48 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:48 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:49 GMT
ADD file:30824c4c48e357fcf148e8ee0fe3cf5cf087fee59fee3fc774223970266785b5 in / 
# Mon, 14 Dec 2026 20:14:49 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:16:30 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Wed, 16 Dec 2026 04:16:30 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:16:30 GMT
ENV JAVA_VERSION=8.0.8.76
# Wed, 16 Dec 2026 04:18:15 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='fbd9e50f46e3dd51374fa55394ef6e46469a57a2700a73056ba134a3fe6a1348';          YML_FILE='8.0/sdk/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='76c3ec1437c5362e44f2ba33745fcb3309b2c18fbdf5b838a6db4d50f7124495';          YML_FILE='8.0/sdk/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='b123a5b81896cad28071beb422f3f7d467a9a403097db4525187c2020063b9ee';          YML_FILE='8.0/sdk/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Wed, 16 Dec 2026 04:18:15 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
# Wed, 16 Dec 2026 08:12:25 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 08:12:25 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 08:12:25 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 08:12:25 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 08:12:25 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 08:12:25 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 08:12:25 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 08:12:25 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 08:12:25 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 08:12:25 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 08:12:25 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 08:12:25 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 08:12:25 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:baf3956426b583406249fa33cb11a6b6f45d2739c7afe9bd83a5e028ed571c81`  
		Last Modified: Mon, 14 Dec 2026 21:36:04 GMT  
		Size: 28.3 MB (28347483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74e5423c1132abe8b0015bfcf8b7a2c376e313dfa61d3233ed230245c7f15c2a`  
		Last Modified: Wed, 16 Dec 2026 04:17:36 GMT  
		Size: 1.4 MB (1395082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:167481a1db757ab8c03a9261f4148350ee509f982aa58dae0cb248cb84ea1bc3`  
		Last Modified: Wed, 16 Dec 2026 04:19:05 GMT  
		Size: 168.8 MB (168801961 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69d4bc047d34af7ead6a87feaa5fe31abadf0f88dc47b1ec0c86ae4f3af9a099`  
		Last Modified: Wed, 16 Dec 2026 08:13:16 GMT  
		Size: 3.1 MB (3065044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbc6d7a306716a78311e2896d983494940ff7912ca7c6073e8f161e82715d2b8`  
		Last Modified: Wed, 16 Dec 2026 08:13:16 GMT  
		Size: 9.4 MB (9351266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70ccfc26c67fda919eeb873644d7e7c52eba639f4698f9f8be5212e6e7fd0f5d`  
		Last Modified: Wed, 16 Dec 2026 08:13:16 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9049d60018aed23a4f598b9eac7ceb4d85955b5967c6b89064d61b57c2de30ad`  
		Last Modified: Wed, 16 Dec 2026 08:13:16 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibmjava-8` - unknown; unknown

```console
$ docker pull maven@sha256:18395f0b2a2895cd4ee9bf9c135a851ee57e2276f5769ddf175c24432dc552e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3029125 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8bbda73502a982ca731c714d83b8a7a7cda427e81c3faaffb5adb11d2fefca72`

```dockerfile
```

-	Layers:
	-	`sha256:892a82bd305de13902d4eb8f012b4abe7fddd693ce658ead734a7fa4a2e6b741`  
		Last Modified: Wed, 16 Dec 2026 08:13:16 GMT  
		Size: 3.0 MB (3012342 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ee4677b96907623cca2dc03e6488bfe9da690913217060b637e6154d017fbbc`  
		Last Modified: Wed, 16 Dec 2026 08:13:15 GMT  
		Size: 16.8 KB (16783 bytes)  
		MIME: application/vnd.in-toto+json
