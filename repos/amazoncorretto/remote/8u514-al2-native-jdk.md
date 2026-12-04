## `amazoncorretto:8u514-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:b25b9bce1d9dd5723b05ad3a8c1f87a747db2bf69c765c6924f5958071cf8798
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cbc2151bff796b98eb93018f4033e66e4d8a4d208e4ae5219150ac9c0e83088a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.1 MB (138117628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7d4c95232ac2bcffb01f59ed9b6b1b23846689629df40873263d335f95e9778`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:55 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 01:09:55 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:09:55 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65c5642bcb264b13d2d43fd9a94f4635cf73a0cdabe28240c5597811bd76f921`  
		Last Modified: Fri, 04 Dec 2026 01:10:13 GMT  
		Size: 75.2 MB (75187017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3a656be4f38eb09d101638d65ef267391b52e150edb2c0e04f6b4dcbd073ae34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6333272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e27231de8f5fff02a70d0b04f16bc8d95ab823b429cbf6cb7a29336bc578143f`

```dockerfile
```

-	Layers:
	-	`sha256:f72fc2b31a57fdc49581b1e5c766aaf903562ec795f0e0acb685bc8b2b39c791`  
		Last Modified: Fri, 04 Dec 2026 01:10:11 GMT  
		Size: 6.3 MB (6323435 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e43a588ca61df68b9af598a26aa0e7b3a715b230b276d1d854a706c953d8d011`  
		Last Modified: Fri, 04 Dec 2026 01:10:10 GMT  
		Size: 9.8 KB (9837 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:abc00664cee7b0ae54c7a32f0074a163536f1de5f941acd0727134bf41afc362
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.7 MB (132744649 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ec102475dbe0b9e39f705a1b2772755699f63553a9ef6ddc70f9bbd1bffacf`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:37 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 01:09:37 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:09:37 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39978e2a2e6a5bfe30a820b503783a55fd78cdd9abfad32ff2fb8c9833d34973`  
		Last Modified: Fri, 04 Dec 2026 01:09:54 GMT  
		Size: 68.0 MB (67967996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e8f351af89216e1be8549b160ba58cceb695f6b6bb8853e3531f63a172961be9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6135854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9fc8f0576a7837114652c0ec163b05c8b1c9eb5e279fce0425748dbcf24b59e`

```dockerfile
```

-	Layers:
	-	`sha256:20fac2cbdf34c2a3af5cad67165e24a3ce65b7de7a4478b4f267e794f5139dca`  
		Last Modified: Fri, 04 Dec 2026 01:09:52 GMT  
		Size: 6.1 MB (6125937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:adba38f7bc4b8bf3858954e7bdf2a0269eeea4d947b2839f5a6c3fb98d784c68`  
		Last Modified: Fri, 04 Dec 2026 01:09:52 GMT  
		Size: 9.9 KB (9917 bytes)  
		MIME: application/vnd.in-toto+json
