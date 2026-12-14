## `ibmjava:8-sfj`

```console
$ docker pull ibmjava@sha256:dcbeb4f96b5255a8560b675fb1b80dbd40b6df9c4b23ea173b2677dd0cca9a64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `ibmjava:8-sfj` - linux; amd64

```console
$ docker pull ibmjava@sha256:c54ec9ffccf32c0b676239c27a652127f654b0535dc0d35506e7d5f636a1f884
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **103.0 MB (102998597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3686f0e16c1c16a94d9ef5372b8927a4ba94b1a839bba82cf270ca7be0d5c4be`
-	Default Command: `["\/bin\/bash"]`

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
# Mon, 14 Dec 2026 19:55:04 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Mon, 14 Dec 2026 19:55:04 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 19:55:04 GMT
ENV JAVA_VERSION=8.0.8.76
# Mon, 14 Dec 2026 19:55:25 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='1f8768840eb992a1de5644a5033f97426947c6d76f56c1887d3445f3fad632a4';          YML_FILE='8.0/sfj/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='f208ce0dde657eb47ec1c5c315d1287822f09e7d1726c9b9b76202e22014fbd9';          YML_FILE='8.0/sfj/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='211c5ae1dda85c4d7a765af66f2813c2f59fdfdf43aab2a101c5732d8c066b15';          YML_FILE='8.0/sfj/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Mon, 14 Dec 2026 19:55:25 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b7c7a11dbc19a35d01741153123de9474ff4708612a1a668cf9af17739566a`  
		Last Modified: Mon, 14 Dec 2026 19:55:35 GMT  
		Size: 1.4 MB (1388757 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bfb3698395a6628677945abfef0b3f9291aab923f2ffeeba90274aed4157836`  
		Last Modified: Mon, 14 Dec 2026 19:55:37 GMT  
		Size: 71.5 MB (71540025 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibmjava:8-sfj` - unknown; unknown

```console
$ docker pull ibmjava@sha256:7cf851bad2da69ad71b8fac0f8352fe0aadf9c3c71dfb89e5c92d3733a3e6496
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2149704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc4eb17d4a3e4dff42efe63ee80029c8615591a809be823f5684aafdb4554d92`

```dockerfile
```

-	Layers:
	-	`sha256:cf4813b574cf010d5c080a27f199f2421fe87bcb82f6fce1104c0f8adcd4a583`  
		Last Modified: Mon, 14 Dec 2026 19:55:35 GMT  
		Size: 2.1 MB (2137103 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb761ab7058fe7b76f943fcc274290dc614fc5dba7cdb83476bdbb6f782d43e0`  
		Last Modified: Mon, 14 Dec 2026 19:55:35 GMT  
		Size: 12.6 KB (12601 bytes)  
		MIME: application/vnd.in-toto+json

### `ibmjava:8-sfj` - linux; ppc64le

```console
$ docker pull ibmjava@sha256:2464c108bc975e4ba19e20114bfdb252ab0d75032a3183f6701765e5ff254993
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.8 MB (108811788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5df98145a0910487eb20db1b614356ce87f6d78545e9a04ddb53999ecb3e4b1f`
-	Default Command: `["\/bin\/bash"]`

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
# Mon, 14 Dec 2026 19:55:34 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='1f8768840eb992a1de5644a5033f97426947c6d76f56c1887d3445f3fad632a4';          YML_FILE='8.0/sfj/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='f208ce0dde657eb47ec1c5c315d1287822f09e7d1726c9b9b76202e22014fbd9';          YML_FILE='8.0/sfj/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='211c5ae1dda85c4d7a765af66f2813c2f59fdfdf43aab2a101c5732d8c066b15';          YML_FILE='8.0/sfj/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Mon, 14 Dec 2026 19:55:34 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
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
	-	`sha256:b1f7de29c9791fd4a33fbbafd3fe4b90723e8fc9854bda679d2ef32070548d1a`  
		Last Modified: Mon, 14 Dec 2026 19:55:56 GMT  
		Size: 72.3 MB (72314566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibmjava:8-sfj` - unknown; unknown

```console
$ docker pull ibmjava@sha256:4733d1e5c5075bad5e75abbd85a2b551a55e4a261fbc3fbb58fb17a87ba76da8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154239 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44a1519f0d14308061991809ec942e30cb007b0820bb08f48c30ce0d7454c6b0`

```dockerfile
```

-	Layers:
	-	`sha256:f12444a7382cc28ca08f07565aaa1f4a6e327d705f570653e4bedc3f83f614f1`  
		Last Modified: Mon, 14 Dec 2026 19:55:54 GMT  
		Size: 2.1 MB (2141604 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fd64e46634dccb78f405f286a0fd81c9d875377179322f44215f7fcbde2618bf`  
		Last Modified: Mon, 14 Dec 2026 19:55:54 GMT  
		Size: 12.6 KB (12635 bytes)  
		MIME: application/vnd.in-toto+json

### `ibmjava:8-sfj` - linux; s390x

```console
$ docker pull ibmjava@sha256:a8ff6f1ca2edc294d1ae849b8df37e909838c60567177f4cd19376bc13d142b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **105.0 MB (104988833 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c747f5f1008a2a0461ca8353b6f1cd9f1918b1891d97f5f465654de2273c3a8c`
-	Default Command: `["\/bin\/bash"]`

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
# Mon, 14 Dec 2026 19:56:02 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='1f8768840eb992a1de5644a5033f97426947c6d76f56c1887d3445f3fad632a4';          YML_FILE='8.0/sfj/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='f208ce0dde657eb47ec1c5c315d1287822f09e7d1726c9b9b76202e22014fbd9';          YML_FILE='8.0/sfj/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='211c5ae1dda85c4d7a765af66f2813c2f59fdfdf43aab2a101c5732d8c066b15';          YML_FILE='8.0/sfj/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Mon, 14 Dec 2026 19:56:02 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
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
	-	`sha256:bb2419e7362e0bd047e57dc0bd2cc9bdaf2295f213d1e45e6466758e2e8c2caf`  
		Last Modified: Mon, 14 Dec 2026 19:56:35 GMT  
		Size: 75.1 MB (75055369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibmjava:8-sfj` - unknown; unknown

```console
$ docker pull ibmjava@sha256:b844d4e22251e10bb8163da8a1958a24b64c1237fa0fa8bad41b9ac2c2d78c41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2153326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c0a2f4e0ec1e9d22c88fa41ed95a4057f23aee396f96fdf71b49f54096434dc`

```dockerfile
```

-	Layers:
	-	`sha256:e5bf99bce63405aa968decf08bbc6aba3f04287a4f5f4198b8ea4a49a5bbc820`  
		Last Modified: Mon, 14 Dec 2026 19:56:33 GMT  
		Size: 2.1 MB (2140725 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:391759794d1353746007496b982ed2a2c1bf8499c90a24eaa6d4fb90afe68362`  
		Last Modified: Mon, 14 Dec 2026 19:56:32 GMT  
		Size: 12.6 KB (12601 bytes)  
		MIME: application/vnd.in-toto+json
