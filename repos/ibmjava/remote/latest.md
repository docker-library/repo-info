## `ibmjava:latest`

```console
$ docker pull ibmjava@sha256:a833772f34a0cef5d66a40cee61c18976bea9dd4577a9c67e2fed59259469774
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `ibmjava:latest` - linux; amd64

```console
$ docker pull ibmjava@sha256:e9d7ad9f6dd9e7cc10c9eac36fdab62dc94e7507181daf2a04772daed1b48812
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.2 MB (168210154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9029a5d3e225fa0bef93ff13b97b0a6b05c0aef3849898502b52dd781682552`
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
# Wed, 16 Dec 2026 02:42:27 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Wed, 16 Dec 2026 02:42:27 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:42:27 GMT
ENV JAVA_VERSION=8.0.8.76
# Wed, 16 Dec 2026 02:43:06 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='56d2942dc8d525ffb5ecf41a2e0994ea025b8b1c9ca200f636e19821b4d80368';          YML_FILE='8.0/jre/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='b3cbd250bbd5c5224bec54cf1e2d7b480456039a434b17aa1ba057a21802f9d6';          YML_FILE='8.0/jre/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='bc7441950030c7d4fc1045a6cc464a179e365990f8b8b293b7a0b936497563bc';          YML_FILE='8.0/jre/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Wed, 16 Dec 2026 02:43:06 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff0c4d79e6ddd3b71237c926c385658eb16ba898ff6e1974f81a9dee79434e91`  
		Last Modified: Wed, 16 Dec 2026 02:43:45 GMT  
		Size: 1.4 MB (1388756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85944df32ffe328887db94bb9441e884de8aa7646c2ede9527300168a21ddd5e`  
		Last Modified: Wed, 16 Dec 2026 02:43:48 GMT  
		Size: 136.9 MB (136944190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibmjava:latest` - unknown; unknown

```console
$ docker pull ibmjava@sha256:8ce3e4d40212fc01c83df9d576849beb1543b576e1d9a826790968e99a10ca12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2186559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff993c82239e081b4a8f53e66ada78679de91fc65982501be70b799f7f9b6a77`

```dockerfile
```

-	Layers:
	-	`sha256:77ab5a9e0252542886b56eb9d5590b4712eaedc42bc325b05180b9bd306baad9`  
		Last Modified: Wed, 16 Dec 2026 02:43:45 GMT  
		Size: 2.2 MB (2173367 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4546b8ecb5769eb617b67132bae1381a956da68249c31f1fb727c2f076570edd`  
		Last Modified: Wed, 16 Dec 2026 02:43:45 GMT  
		Size: 13.2 KB (13192 bytes)  
		MIME: application/vnd.in-toto+json

### `ibmjava:latest` - linux; ppc64le

```console
$ docker pull ibmjava@sha256:344493f0af029b82a8ee2ad9034a44d4c2ea25de68ad4319a133238534d61c18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.8 MB (173836566 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ab1be1ef183b183247d2d6c807ea1137cff8dc099615122432c4003618bd94b`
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
# Wed, 16 Dec 2026 04:47:21 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='56d2942dc8d525ffb5ecf41a2e0994ea025b8b1c9ca200f636e19821b4d80368';          YML_FILE='8.0/jre/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='b3cbd250bbd5c5224bec54cf1e2d7b480456039a434b17aa1ba057a21802f9d6';          YML_FILE='8.0/jre/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='bc7441950030c7d4fc1045a6cc464a179e365990f8b8b293b7a0b936497563bc';          YML_FILE='8.0/jre/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Wed, 16 Dec 2026 04:47:21 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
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
	-	`sha256:26f36b081930b3da348c60c423630601f56f042e7311ab789b0ffbf5348e28e9`  
		Last Modified: Wed, 16 Dec 2026 04:48:26 GMT  
		Size: 137.5 MB (137529712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibmjava:latest` - unknown; unknown

```console
$ docker pull ibmjava@sha256:23c9ea66d2b0ecc8d6f776c1cf658c47242dd9f071fe0af9c47a28d1b1ca2241
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2189868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b66c3376a04362ef4d5ac596bc638c6b431a938f1e8d1779d011c6bb1841108`

```dockerfile
```

-	Layers:
	-	`sha256:07f3f40f34b82ae6719d93d17d116c230c170a862940f6524333bcb482726fb1`  
		Last Modified: Wed, 16 Dec 2026 04:48:23 GMT  
		Size: 2.2 MB (2176630 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1214a5db10513d8082667e5c873b410451f41f944a9162e144d2cb7c4c1afaa0`  
		Last Modified: Wed, 16 Dec 2026 04:48:23 GMT  
		Size: 13.2 KB (13238 bytes)  
		MIME: application/vnd.in-toto+json

### `ibmjava:latest` - linux; s390x

```console
$ docker pull ibmjava@sha256:1fb490905da1a13bd42166e49971e40a56d342ddc8a28614eabaa0550d9d80c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.0 MB (167995293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f83293f99c9dacb86380b02aaaee2557b99df8a3846980514fd8faef4380b288`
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
# Wed, 16 Dec 2026 04:16:25 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Wed, 16 Dec 2026 04:16:25 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:16:25 GMT
ENV JAVA_VERSION=8.0.8.76
# Wed, 16 Dec 2026 04:17:11 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='56d2942dc8d525ffb5ecf41a2e0994ea025b8b1c9ca200f636e19821b4d80368';          YML_FILE='8.0/jre/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='b3cbd250bbd5c5224bec54cf1e2d7b480456039a434b17aa1ba057a21802f9d6';          YML_FILE='8.0/jre/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='bc7441950030c7d4fc1045a6cc464a179e365990f8b8b293b7a0b936497563bc';          YML_FILE='8.0/jre/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Wed, 16 Dec 2026 04:17:11 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
```

-	Layers:
	-	`sha256:baf3956426b583406249fa33cb11a6b6f45d2739c7afe9bd83a5e028ed571c81`  
		Last Modified: Mon, 14 Dec 2026 21:36:04 GMT  
		Size: 28.3 MB (28347483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc9ffb11627e20174ff2dec982c254e6a14397fe68871712c3ade3cf70265396`  
		Last Modified: Wed, 16 Dec 2026 04:17:54 GMT  
		Size: 1.4 MB (1395045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd1bbb7648c9e1c0d18fd62b28c3ad6b6b8413cd911800a41a16f2b0816afa48`  
		Last Modified: Wed, 16 Dec 2026 04:17:56 GMT  
		Size: 138.3 MB (138252765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibmjava:latest` - unknown; unknown

```console
$ docker pull ibmjava@sha256:41eaf2d2fdd9697e8d1a37e789b0c49907072fe334ab7858cf8330ebddaa466e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2186445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9873a480476693207dc9f0b0398cf409f5adf1f4fb923ad13deb37e33765925f`

```dockerfile
```

-	Layers:
	-	`sha256:432d8be15d9c29b301ae3ab9db1eea375a7bbb8065d5b5c5e6a5c9b84a24e244`  
		Last Modified: Wed, 16 Dec 2026 04:17:54 GMT  
		Size: 2.2 MB (2173254 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:401876add9493599e953dc9bc396b5598772d65df93f03ff125ddff1ad028dd7`  
		Last Modified: Wed, 16 Dec 2026 04:17:54 GMT  
		Size: 13.2 KB (13191 bytes)  
		MIME: application/vnd.in-toto+json
