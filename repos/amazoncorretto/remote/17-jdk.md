## `amazoncorretto:17-jdk`

```console
$ docker pull amazoncorretto@sha256:2c83477131e6d963056a6b5f309d566d025e49dc02df87f279539d96e2358848
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:373d4a6f8ccad7381e747e768b219d73d1b038e9f42d688a51b0d61e786759df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.1 MB (212052618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7428bab6796d76716b9b319ecc5c0006eb9fc783744f7bd93a32e7174933ec08`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:29 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:20:29 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:20:29 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:20:29 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:20:29 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5009b06f7412f092e906c4bd0654f5630dab6ecbe34ff3f43c659da19ea2c41`  
		Last Modified: Wed, 16 Dec 2026 03:21:18 GMT  
		Size: 157.4 MB (157428727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:20770ab902bd08a7e1f49957a4dca9645c874c6f0ae92fa82d3a849e314e136c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5387973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:657d96906f0baa9469403a4815550db979cc021dff3386932099cd7df628880f`

```dockerfile
```

-	Layers:
	-	`sha256:a79638b8ee28c2e732cd8ef7975d488fccde0ab39351703d1577c9529747e014`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 5.4 MB (5377257 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5864bea453971c50d7ce2ebd69071b5f02d6404c4456f648f186fed9317d8ccb`  
		Last Modified: Wed, 16 Dec 2026 03:21:14 GMT  
		Size: 10.7 KB (10716 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:9e22c865546afbd6dd33cbf253c57a9309f536cf4f33fd4a189c3f9d1c8356a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.8 MB (209780554 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07c1cbe5107e7d76af48f681b6a6de92ae9945de8434edc9cb5b4fd87443748a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:47:58 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:47:58 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:47:58 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:47:58 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:47:58 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:47:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b5990ced06b50d2a31b8ac114055219071d7befd8c3af79a341a3172b755b9b`  
		Last Modified: Wed, 16 Dec 2026 03:48:48 GMT  
		Size: 156.3 MB (156292760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8a9ac04a1a7d7f13e8664d99d5912cd818ad45f485ea708a6119321f5d40452d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5387068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fa37f0094722291603883f48aaec47cc40a25675bf7ccbcafca0e865ccd7356`

```dockerfile
```

-	Layers:
	-	`sha256:e7115e7d4553b4921905753990ad8bb2b05791ef514cce24b5434ce76ff0be13`  
		Last Modified: Wed, 16 Dec 2026 03:48:45 GMT  
		Size: 5.4 MB (5376224 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:35c226c545d35b3dc637ebf16abd8513839705f7b9dc163e4b16a5de4320137c`  
		Last Modified: Wed, 16 Dec 2026 03:48:44 GMT  
		Size: 10.8 KB (10844 bytes)  
		MIME: application/vnd.in-toto+json
