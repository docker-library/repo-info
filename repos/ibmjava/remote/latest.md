## `ibmjava:latest`

```console
$ docker pull ibmjava@sha256:23b83e2c65fe081caacb1cd7322b0a6e3e65804013f85c28583fd49cf97f98fd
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
$ docker pull ibmjava@sha256:571a10c7fa7903e833562ea4fc27064151495a51b838f0ab803c36a00f75b4cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.4 MB (168402767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b24c0f5f55cdbc66698e0b28a4ca0ce2c569fbbfb614d9f91cc62120f65db7a9`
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
# Mon, 14 Dec 2026 19:55:03 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Mon, 14 Dec 2026 19:55:03 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 19:55:03 GMT
ENV JAVA_VERSION=8.0.8.76
# Mon, 14 Dec 2026 19:55:56 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='56d2942dc8d525ffb5ecf41a2e0994ea025b8b1c9ca200f636e19821b4d80368';          YML_FILE='8.0/jre/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='b3cbd250bbd5c5224bec54cf1e2d7b480456039a434b17aa1ba057a21802f9d6';          YML_FILE='8.0/jre/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='bc7441950030c7d4fc1045a6cc464a179e365990f8b8b293b7a0b936497563bc';          YML_FILE='8.0/jre/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Mon, 14 Dec 2026 19:55:56 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:342d5ff1fa5e3f6540d09d0bb45db4dd2975b9d04c83325f416b90f916409293`  
		Last Modified: Mon, 14 Dec 2026 19:56:09 GMT  
		Size: 1.4 MB (1388796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d9081f93fd388eebb8bfe9ae63c2309128bbbb233f7e94fd5f350a59637c62`  
		Last Modified: Mon, 14 Dec 2026 19:56:12 GMT  
		Size: 136.9 MB (136944156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibmjava:latest` - unknown; unknown

```console
$ docker pull ibmjava@sha256:2829cc9147634be31e7138d6deb336555a358681f7dcb771b4032c9616cb2314
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2167862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee361dbdce4da782fb5eee62049fd657977575929cdd9bd5534b7338dd922cac`

```dockerfile
```

-	Layers:
	-	`sha256:589473bb257c560a0fbc178b607a457c6adf580ade124b111befdd0b88d1b6b7`  
		Last Modified: Mon, 14 Dec 2026 19:56:09 GMT  
		Size: 2.2 MB (2154670 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:72c733b6488f2f70b277dc31bf9d6663f782e056b3dbeec6ac0f1f0df1752922`  
		Last Modified: Mon, 14 Dec 2026 19:56:09 GMT  
		Size: 13.2 KB (13192 bytes)  
		MIME: application/vnd.in-toto+json

### `ibmjava:latest` - linux; ppc64le

```console
$ docker pull ibmjava@sha256:d2d0aca5973c4d2747d077de67c402b6d5f644f16063eb83666182f2a02cbb97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.0 MB (174026983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f601de38db82311ed7ff8263ba4f4e3042abf754b0e07bfdc302da5aec3a7535`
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
# Mon, 14 Dec 2026 19:55:55 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='56d2942dc8d525ffb5ecf41a2e0994ea025b8b1c9ca200f636e19821b4d80368';          YML_FILE='8.0/jre/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='b3cbd250bbd5c5224bec54cf1e2d7b480456039a434b17aa1ba057a21802f9d6';          YML_FILE='8.0/jre/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='bc7441950030c7d4fc1045a6cc464a179e365990f8b8b293b7a0b936497563bc';          YML_FILE='8.0/jre/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Mon, 14 Dec 2026 19:55:55 GMT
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
	-	`sha256:731223746c31bda90b93f4522e8f1ae25f2ed04dd221d2a2ab991f40a6827766`  
		Last Modified: Mon, 14 Dec 2026 19:56:27 GMT  
		Size: 137.5 MB (137529761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibmjava:latest` - unknown; unknown

```console
$ docker pull ibmjava@sha256:00fa6455b370647c32d34c1c73547b2cd716db14e5be3b83007989960503c491
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2171198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efa9841c8be5da057636225610fef15e0e58d2ce611e7b84aa29f5266a426029`

```dockerfile
```

-	Layers:
	-	`sha256:a21c87bfcb7275d5a15859ff69ce905e342c5bf93148320d3bc9ed0e8f935760`  
		Last Modified: Mon, 14 Dec 2026 19:56:23 GMT  
		Size: 2.2 MB (2157960 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b36c9f87bec5b1c0b15e52be042f5e108b69f04755b55cbcbf49de9f41552b42`  
		Last Modified: Mon, 14 Dec 2026 19:56:23 GMT  
		Size: 13.2 KB (13238 bytes)  
		MIME: application/vnd.in-toto+json

### `ibmjava:latest` - linux; s390x

```console
$ docker pull ibmjava@sha256:5ab4631d6707c42c51459428e483636fc6490c13feceb2052dd5b80d0b45ead2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.2 MB (168186271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:444b9d3be5c1839155573ac3ab7e3cc46c8b3efb5a0535dadbf24fd13851cfa7`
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
# Mon, 14 Dec 2026 19:55:25 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Mon, 14 Dec 2026 19:55:25 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 19:55:25 GMT
ENV JAVA_VERSION=8.0.8.76
# Mon, 14 Dec 2026 19:56:06 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='56d2942dc8d525ffb5ecf41a2e0994ea025b8b1c9ca200f636e19821b4d80368';          YML_FILE='8.0/jre/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='b3cbd250bbd5c5224bec54cf1e2d7b480456039a434b17aa1ba057a21802f9d6';          YML_FILE='8.0/jre/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='bc7441950030c7d4fc1045a6cc464a179e365990f8b8b293b7a0b936497563bc';          YML_FILE='8.0/jre/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Mon, 14 Dec 2026 19:56:06 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
```

-	Layers:
	-	`sha256:0210d82c56b8b437087f28e0731e9e1fcb3ad03a1ea704993d475df7f4fc3a8d`  
		Last Modified: Tue, 17 Nov 2026 10:29:39 GMT  
		Size: 28.5 MB (28539018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:559c8da2113e3722766d9c54742e90cbb6bd0b70413994e2729dc762bb08c2e2`  
		Last Modified: Mon, 14 Dec 2026 19:56:44 GMT  
		Size: 1.4 MB (1394487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2091d9a59f2c8338f83cbb4ffaaa8900f5448435a0fafe05bf45e5030fc07e1`  
		Last Modified: Mon, 14 Dec 2026 19:56:48 GMT  
		Size: 138.3 MB (138252766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibmjava:latest` - unknown; unknown

```console
$ docker pull ibmjava@sha256:a1bdb0eef668ffe75c6c2895323da1ae4ef76c9b8cf45ffc87d5feca205377d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2167809 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2dce0bc255ea8b2683a948c2b58d72693e2066595edb9ea1d3891989423215bc`

```dockerfile
```

-	Layers:
	-	`sha256:bab2d06d417e9f2adce2968a57e00eba13a28cd79b18554af326d051ad4b0cfc`  
		Last Modified: Mon, 14 Dec 2026 19:56:44 GMT  
		Size: 2.2 MB (2154617 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8692bdb76ee5dd36d5b05bf9153d23bddaca0c41eaaa039cd16e4a24c52562a`  
		Last Modified: Mon, 14 Dec 2026 19:56:43 GMT  
		Size: 13.2 KB (13192 bytes)  
		MIME: application/vnd.in-toto+json
