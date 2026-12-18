## `amazoncorretto:8u514-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:6d2dab6ca22296e2b2a6667d71b645d4ac80ce15bc1e814fcc5c7bca54a724a4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:a3d4c173d11b03ec1b471c5b54e7d1d65607d4eddd6382beb16c34d0b04c0e8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.1 MB (138108563 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:acfd89c13b696e46017afc44939cabfa7fdcff0dacedcd2ef64fe5a8464c6ecd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:17 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:10:17 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:10:17 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e251af7ee921e5fd8faf8c5781cb3fd015f3c804b397b0a7c8d9a2e98671d9c4`  
		Last Modified: Thu, 17 Dec 2026 22:10:57 GMT  
		Size: 75.2 MB (75173449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9927154ac3a761f751a579db33d51f954e8da1323664b90dc1717bf7566040f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6412043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba22a72b5ed9c9c96f71a6c14729156b917aca9f1bcbb2e7b16b9bf2b5c9a84e`

```dockerfile
```

-	Layers:
	-	`sha256:a7c0ab831510cac849ff9c6cb8a3194851ac88f6fdc982dee0ccba23262135d5`  
		Last Modified: Thu, 17 Dec 2026 22:10:55 GMT  
		Size: 6.4 MB (6402206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e764191feee2648b390ebc64b66daef050a453f6b4d1c63b9d629214448650d0`  
		Last Modified: Thu, 17 Dec 2026 22:10:54 GMT  
		Size: 9.8 KB (9837 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:84f7eb276149ea7c93fc3280cd71799afd19d95c5db20c2c634ebbd39622ed65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.8 MB (132796941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18272fe154631613d61cad4b485e3ba399509ea8f690a3b5a21b42c3c708ad86`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:52 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:52 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:09:52 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:52 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5821f41ea3fb10b5eac16713424ecffd2fbcd2010efabad020156350017fb14e`  
		Last Modified: Thu, 17 Dec 2026 22:10:36 GMT  
		Size: 68.0 MB (68002357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:870ac93b26e33ea28adb494544b69e0066414cfe3f412b477c99c913a69a2094
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6198474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06d98ef92571697646867ba6a7391efc1c0f4313920cf448295dc16507a6af06`

```dockerfile
```

-	Layers:
	-	`sha256:4a3d1626f04f1f6e975087c95050c8cddcea58dbf38f471157ca20455d621609`  
		Last Modified: Thu, 17 Dec 2026 22:10:34 GMT  
		Size: 6.2 MB (6188557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d207d80388e9e5b5e0a1812f562716f343b60497dc24cb108ea9fb88f97a9283`  
		Last Modified: Thu, 17 Dec 2026 22:10:34 GMT  
		Size: 9.9 KB (9917 bytes)  
		MIME: application/vnd.in-toto+json
