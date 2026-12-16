## `amazoncorretto:8u514-al2-native-jre`

```console
$ docker pull amazoncorretto@sha256:9dd0b77a24534316c9d7f258fdeaaa036725f60e10be7aba2994deef20325292
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:1ac23349fe653b5343a41c5f730d0563f58c681de9b1f19a3ba93b72e7ec4f49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.5 MB (123492189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:313ab777b2b81c9608c782ee473bb8d60be64abb2c3a4a318afeb63709bf7fb5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:55 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:55 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:18:10 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:18:10 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:18:10 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:18:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:662d7a8c9b3a8b9e94598c09a4ec8df7236865d018869c75fff47ba00d5b26ad`  
		Last Modified: Wed, 16 Dec 2026 03:18:55 GMT  
		Size: 60.6 MB (60552520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:34d6cdfd0f98f6b3c474f246000d741ccc59cc368bad82f41848e903890bb5fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5936707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c1eafc23923ce6b4d677b935ca60b359e6a50386871ac60f2f42d43031e12e7`

```dockerfile
```

-	Layers:
	-	`sha256:a92beee28b86ecd5d69aeb6cb42699a5f63879f059386af4d5be0d7c1a9aefbe`  
		Last Modified: Wed, 16 Dec 2026 03:18:54 GMT  
		Size: 5.9 MB (5926908 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5877344d40b695c14453847be4d770c0e2ef7dbf1b08ea80e2218c028d6106ed`  
		Last Modified: Wed, 16 Dec 2026 03:18:54 GMT  
		Size: 9.8 KB (9799 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:18118bc34d892a2813c8639d12c68577badac3d1ea0fff2460cd2554c495905e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.1 MB (118078703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c7ed9511a2ce522028feec7ad29cfa2c025a3e5d36764b350dd8178bdb72b07`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:40 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:40 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:49:43 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:49:43 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:49:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:49:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:614a51257e9aefb8c4ea3cb9753969eda38214c70fe5b7f4601791ef7c61c0df`  
		Last Modified: Wed, 16 Dec 2026 03:50:25 GMT  
		Size: 53.3 MB (53279242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1befe145c62c2ad5b232980d9cd006758e09be6ace982a9c1f510d7ce5cc9c39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5722606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5039a1581b10f639326ac0c51c49e1ae133a5bc2f0f8c04b81195518c811135f`

```dockerfile
```

-	Layers:
	-	`sha256:1912017b8e7dc67a545dc2ff9f4d713ac673586cde39661d5be30c6ede0cc660`  
		Last Modified: Wed, 16 Dec 2026 03:50:24 GMT  
		Size: 5.7 MB (5712726 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e4291c10d1edcbfaa4d1c61bb41efd6b0bee8438bf09dbc5eae4531746ff0c11`  
		Last Modified: Wed, 16 Dec 2026 03:50:23 GMT  
		Size: 9.9 KB (9880 bytes)  
		MIME: application/vnd.in-toto+json
