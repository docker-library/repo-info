## `amazoncorretto:8u514-al2-native-jre`

```console
$ docker pull amazoncorretto@sha256:42f65b1dd1196cb64aaaf012047eeaf30f37c202b4766d2ecd0d3ecfa2c4449f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:9c210ea39326f0070bb2fd2789e09399a0f480025bf3ab517ffde901d26fd7d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.5 MB (123479393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cda78c3454010b06bb97a52bf18052a9a2a994c273df9fc53003a0b5f1f7c2c5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:48 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 01:09:48 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:09:48 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d603c7d91db2b3356ee7baab41f6bc1cd21b87ce420d908428a5fc982918527a`  
		Last Modified: Fri, 04 Dec 2026 01:10:04 GMT  
		Size: 60.5 MB (60548782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5a2285c3cad6fd22d715c723eb10515e1003e760a1f719a41dffd4267fd5c9cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5869718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49f7ef88613f7dec476bc06095ebf1d051715d0018e5468a65e2e16f085c5341`

```dockerfile
```

-	Layers:
	-	`sha256:68d0affd310f65717fa42bf6ca12e615ac10fb7c4cb6361424cdc2239ac82bd4`  
		Last Modified: Fri, 04 Dec 2026 01:10:02 GMT  
		Size: 5.9 MB (5859918 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8ceccfe7ae4fc138c760137f901a065e6ad4630655a2b270ffd1e44ac03c3edb`  
		Last Modified: Fri, 04 Dec 2026 01:10:02 GMT  
		Size: 9.8 KB (9800 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:0af427dbb617fc3efc0b02c7e8137fa05b68f8022966e85abc09b5afccb44ed4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.0 MB (118025210 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6930c2db2782b7054dc8ef1f4f26482f34d59daab73351b571352d4128542954`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:29 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 01:09:29 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:09:29 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:247b3d867cf1ece2e2f005f2fcfedd374c07df3722fc0937dbe5531de424abac`  
		Last Modified: Fri, 04 Dec 2026 01:09:44 GMT  
		Size: 53.2 MB (53248557 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:4e9628218d3b5f16c595fbb748267f95a706dc11c637dc6dc7c2b1e49f2bf197
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5671767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef9677b570dbf97d3657ce3cad0df58cb69b4649931c3232b8d6ce3282c76992`

```dockerfile
```

-	Layers:
	-	`sha256:e37a41fd10a108f647f3fb505eeb581cb6fd6ec758dc11b4a0e7b63bb4b442c1`  
		Last Modified: Fri, 04 Dec 2026 01:09:42 GMT  
		Size: 5.7 MB (5661887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d0bdad372e7f2f068668e691ecd628e9e417c52e2f3f8386b20f1dcfb2b1b501`  
		Last Modified: Fri, 04 Dec 2026 01:09:42 GMT  
		Size: 9.9 KB (9880 bytes)  
		MIME: application/vnd.in-toto+json
