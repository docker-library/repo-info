## `ibmjava:8-sdk`

```console
$ docker pull ibmjava@sha256:ee7d5786841633448f7f1367e70c2f43b591275be2a70036c29cb816a4c3db09
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `ibmjava:8-sdk` - linux; amd64

```console
$ docker pull ibmjava@sha256:2f970193d6b5103bbcf74a2fbdd2a8c01737633ea9b8c2843eee787b5b3a0377
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.5 MB (205493751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:733b2ff43d4a735297ef68a83ff2f59593783c631f7dbeb225ed8923f88a943b`
-	Default Command: `["\/bin\/bash"]`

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

### `ibmjava:8-sdk` - unknown; unknown

```console
$ docker pull ibmjava@sha256:677667fbc934b1317d9c79a5a58a7fe9493a9812c5f3fac39a596a6a50948c91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3151828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b3884fe435cebb22494f637fa743e9c78a3387075725dba07b6a766ec45c4d3`

```dockerfile
```

-	Layers:
	-	`sha256:ebbfe455d13a8e777f29f9e1fc63bbe6a4bb738664497379f61afcde7638e245`  
		Last Modified: Wed, 16 Dec 2026 02:45:15 GMT  
		Size: 3.1 MB (3139230 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6555179e545c2c042995b5f7d01b56884de2844add592566f4d0f1ca2ecd245a`  
		Last Modified: Wed, 16 Dec 2026 02:45:15 GMT  
		Size: 12.6 KB (12598 bytes)  
		MIME: application/vnd.in-toto+json

### `ibmjava:8-sdk` - linux; ppc64le

```console
$ docker pull ibmjava@sha256:de804758ddecb8428934ef0dbf247da58ed0d43505b10e0c844dd2e5cd53b1dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.3 MB (211332692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae2abc39cdb8f776711264e24fac21511e00cba716db44342336409abc9790b6`
-	Default Command: `["\/bin\/bash"]`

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

### `ibmjava:8-sdk` - unknown; unknown

```console
$ docker pull ibmjava@sha256:80f753c3570c1d8eee491dc6fc082bdaa4a02afc051b5c6ec0b4fe50c3657899
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3137397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09f981232d24d0b5da25242fb1ff0e7c96d52145e879f845e2177209011fbe1a`

```dockerfile
```

-	Layers:
	-	`sha256:a27f116a0ebad9f55a26e72537e74908bcffd9c87f96721391bb2d060263ef5b`  
		Last Modified: Wed, 16 Dec 2026 04:50:46 GMT  
		Size: 3.1 MB (3124765 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8d17e869419e1935bae98369bd88262b1d2426a364202dc9c2e7b0f16808f751`  
		Last Modified: Wed, 16 Dec 2026 04:50:46 GMT  
		Size: 12.6 KB (12632 bytes)  
		MIME: application/vnd.in-toto+json

### `ibmjava:8-sdk` - linux; s390x

```console
$ docker pull ibmjava@sha256:dd9570a20010c06e9bf07cc84c24ae9cffa66913130b8248020522289b4776d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **198.5 MB (198544526 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6ee9666347f0500703077727d9003d4095f98e3271aacdff2ba08de0e11ecee`
-	Default Command: `["\/bin\/bash"]`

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

### `ibmjava:8-sdk` - unknown; unknown

```console
$ docker pull ibmjava@sha256:facc921675d3653e29018ae001594d679c735d1b584549f8b51ae1d44b1d2091
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2800743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0a81ba7006df2a5f6d1cd472516e2818a3bb7af06abb4bff56edf8538587666`

```dockerfile
```

-	Layers:
	-	`sha256:76e0c12ac09038efc66793f382c98d8e9a4abf9cb0e074480ee1324c321006ae`  
		Last Modified: Wed, 16 Dec 2026 04:19:02 GMT  
		Size: 2.8 MB (2788146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:321986b18d4a2dab6d3cf25627d776178c4293ddb12a407847554b518c25c9a3`  
		Last Modified: Wed, 16 Dec 2026 04:19:02 GMT  
		Size: 12.6 KB (12597 bytes)  
		MIME: application/vnd.in-toto+json
