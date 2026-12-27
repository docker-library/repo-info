## `amazoncorretto:21-jdk`

```console
$ docker pull amazoncorretto@sha256:fc1249635192ffe79bd3ed02a7c8c66898c7008c56aa787d1aaca007e7dd3172
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:f642a0a800ca1a437689622f11c80679b17d0d2425d516a3a5b180a873432ec1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.4 MB (225389842 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:333163fae21c3dbb0a82098b3f8f97970a9908ceffbfe3c2ce1b536fd9df635f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:20 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:23:20 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:23:20 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:20 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:20 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48616990467cc6d698889d6ec77ac718b0fb63aeca2c579903a353f58abac2bf`  
		Last Modified: Sat, 26 Dec 2026 23:24:07 GMT  
		Size: 170.7 MB (170741689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e1ea07fe57c469a21cb048b712f52cd3f6c034126582f6352e817b318b61af6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5390401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b9e25db63f4a5a89b29b51595a37dd4aedfe92a9d3a79c687ee88742c97cec9`

```dockerfile
```

-	Layers:
	-	`sha256:68b8c00271589b36f1537a81d981c667eeb06dbd91764bb51b92047a1f96d254`  
		Last Modified: Sat, 26 Dec 2026 23:24:04 GMT  
		Size: 5.4 MB (5379685 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:961cd717d974202f2f2d524796649607ad89a053452b316699af751130366c44`  
		Last Modified: Sat, 26 Dec 2026 23:24:03 GMT  
		Size: 10.7 KB (10716 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:7bb5d0268e2e6aeeaa4bc3b499e4be7b21c4c384c08deb9125556676c8bcb686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **222.5 MB (222544188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:332fe7b20f1e091fbb0636d267bec217d8e680916eae604ba5d6540708e75af3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:05 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:30:05 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:30:05 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:05 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:05 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a842576ac122ee0f25b30bb7b1415fcb6786ecd42fb96a3946cfd2ac76f5e426`  
		Last Modified: Sat, 26 Dec 2026 23:31:07 GMT  
		Size: 169.0 MB (169032562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ad490b64585d9795aa9f82933c684e608fe942ebd8c83cc97411501fbd75a6b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5389499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15ffa681a111c32ef0f2b6cb6f20b4ee43286623f5821101aaa710bab30bdb79`

```dockerfile
```

-	Layers:
	-	`sha256:a56efb950ffa45f0a7887e89b6c46cb164aacfb8e4bee22b9a53ecd837ef5886`  
		Last Modified: Sat, 26 Dec 2026 23:31:04 GMT  
		Size: 5.4 MB (5378655 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:419a49bb98d0901166a2f06b5273260400584261bbb6dd0acc84043bac413768`  
		Last Modified: Sat, 26 Dec 2026 23:31:03 GMT  
		Size: 10.8 KB (10844 bytes)  
		MIME: application/vnd.in-toto+json
