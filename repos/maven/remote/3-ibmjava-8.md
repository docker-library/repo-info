## `maven:3-ibmjava-8`

```console
$ docker pull maven@sha256:6d5aa794ffece97902f86716d4383fa6e232ec340118605e67ec1cb259d6a5f6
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
$ docker pull maven@sha256:9a826bc26d4444bc5ba95230b1c30e08b923da536b0b182936c68904eb953126
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.0 MB (218019564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54edefb5f5b6c1a85769ea2bc7cbc81c6beb017f9753582c458a707f0bea04b4`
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
# Thu, 17 Dec 2026 02:10:30 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:10:30 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:10:30 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:10:30 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:10:30 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:10:30 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:10:30 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:10:30 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:10:30 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:10:30 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:10:30 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:10:30 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:10:30 GMT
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
	-	`sha256:f8b711f0212fc261a85139ebd0a9589533cf14491723fa683861700a533bfeba`  
		Last Modified: Thu, 17 Dec 2026 02:11:13 GMT  
		Size: 3.1 MB (3123299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4286b696e7668f35851af4f59a6bc0ee6ee6fdf1f39ffa82761be6b2d398d63`  
		Last Modified: Thu, 17 Dec 2026 02:11:13 GMT  
		Size: 9.4 MB (9401484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45596792761145dbed980c45b4a603b9a68879503f07496511ab75ba2e5ee0b5`  
		Last Modified: Thu, 17 Dec 2026 02:11:12 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5156fa7b23b55f6d08dca47dd8903331da4ae0dde9d1cdf6058ff093765ee34c`  
		Last Modified: Thu, 17 Dec 2026 02:11:12 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibmjava-8` - unknown; unknown

```console
$ docker pull maven@sha256:2c30b4ce1ca45274daba03c3c1f985b0c8b510387757ae3a41e440542ee7c660
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3380237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:044bb341278e2eb5dc421f4ceb252106915f5a27348ab32a5c5e8dcb8423b572`

```dockerfile
```

-	Layers:
	-	`sha256:bbed0a140847787163a65d61d76a2c2baf03597722d4a7b9d0e51ebd3f8f4437`  
		Last Modified: Thu, 17 Dec 2026 02:11:13 GMT  
		Size: 3.4 MB (3363454 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:42ddbfa79503238cf83a955f1f83e4e53fdb65b5d520a5b0b0d57ba75e88c322`  
		Last Modified: Thu, 17 Dec 2026 02:11:12 GMT  
		Size: 16.8 KB (16783 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-ibmjava-8` - linux; ppc64le

```console
$ docker pull maven@sha256:f32d02abdf2c40d0a918eba941834ae978d935047672e1c2aee06fa6f80c94b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.7 MB (224668691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa1e135fa62affc06d84b7b69d367dfb52502ada0e1bbf386801813019010278`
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
# Thu, 17 Dec 2026 02:15:22 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:15:22 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:22 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:22 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:15:22 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:15:22 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:15:23 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:15:23 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:15:23 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:15:23 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:15:23 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:15:23 GMT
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
	-	`sha256:31099e5c5c03385ac7e7d6e6c1c8ba49228313eff483e273770da44cdaf66ee1`  
		Last Modified: Thu, 17 Dec 2026 02:16:58 GMT  
		Size: 9.4 MB (9401497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7733691d4809ed4aeb2b440b67611cb200ec2273abf38644e1c08142e1549e95`  
		Last Modified: Thu, 17 Dec 2026 02:16:58 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75b332fa1c9004d71691e78bdf134e402f1646537180001006d7a23275d3023f`  
		Last Modified: Thu, 17 Dec 2026 02:16:58 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibmjava-8` - unknown; unknown

```console
$ docker pull maven@sha256:026817fb4d1de2e2541a79e9e4623e33a607bc371811c92cde509e1313ff059a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3366008 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ed621aa1c9e5cd58ecf9de0fa10aed4abea53a936a5ef9e042bbaf0aee6505a`

```dockerfile
```

-	Layers:
	-	`sha256:476ecc93013555b92e1977a37b4a06b5ee72e14cf2d47b36c9b5ba6bc5b40173`  
		Last Modified: Thu, 17 Dec 2026 02:16:58 GMT  
		Size: 3.3 MB (3349151 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c00fd34ade6a3d40f48712a5348867ce6b4c9d35b61636268dcf298f0188b6d`  
		Last Modified: Thu, 17 Dec 2026 02:16:58 GMT  
		Size: 16.9 KB (16857 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-ibmjava-8` - linux; s390x

```console
$ docker pull maven@sha256:836d2c224c99883fcbe19110bbaedb2a77e2af001b64a88bbf315e41c5549497
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.0 MB (211012065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffc247e5060700532a6870679378a57e3ecf80afbe4af591d34d2e501ce14ae2`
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
# Thu, 17 Dec 2026 02:09:15 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:09:15 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:09:15 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:09:15 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:09:15 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:09:15 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:09:15 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:09:15 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:09:15 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:09:15 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:09:15 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:09:15 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:09:15 GMT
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
	-	`sha256:b39288e86abc226e6af14fb98fcb7b22b9a94aea9ce3ff8dab51f03a10fc9836`  
		Last Modified: Thu, 17 Dec 2026 02:10:07 GMT  
		Size: 3.1 MB (3065015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3455d01b29d8e297160b692d15b2d352e72f48f6bf9713d28dc1232d0ddfd154`  
		Last Modified: Thu, 17 Dec 2026 02:10:07 GMT  
		Size: 9.4 MB (9401496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a06a8281005ebd36871511e4d640fcbb68adc2b2115ec4afc9af5eb40c792dce`  
		Last Modified: Thu, 17 Dec 2026 02:10:07 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82a1720b8af29f4a3e8b0509bd734e95e6a25940dc34cc1a95c137ff4c8cda0b`  
		Last Modified: Thu, 17 Dec 2026 02:10:07 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibmjava-8` - unknown; unknown

```console
$ docker pull maven@sha256:b7bfb9e3db67405a0178158e450fe92d7f305a1bb1e0568185d118dafc0d93e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3029137 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0dd6ac5e938847832ed25e16733f5780510901d69a29c0453a3a0170a266d94`

```dockerfile
```

-	Layers:
	-	`sha256:eaab206a76b4f6cfc5184d47cf50f5b4419f2f4242b632106c176866c9935e4e`  
		Last Modified: Thu, 17 Dec 2026 02:10:07 GMT  
		Size: 3.0 MB (3012354 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc57cb2f2627795aba78e5044ccab20c8c881f33d41a2ea4d90829bcd5a88cda`  
		Last Modified: Thu, 17 Dec 2026 02:10:07 GMT  
		Size: 16.8 KB (16783 bytes)  
		MIME: application/vnd.in-toto+json
