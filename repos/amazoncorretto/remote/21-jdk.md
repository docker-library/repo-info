## `amazoncorretto:21-jdk`

```console
$ docker pull amazoncorretto@sha256:3fccf113e37b732aac4f3e9b150eee18619c306da3204114edfa0e663e3a2fa1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:7331daf7d9c4bfd6242a5788245509726754c0eb0066ee2e212d97cf4e8b22c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.4 MB (225364587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82738a9f75405b15417cb18a3ce65b25fc43089a9ca6b4ddf7ceb11c716d8024`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:28 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:10:28 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:10:28 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:28 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:28 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e573f6e7e9a981948e19c58c4e5c2f44fc0af6c916390cc22ccdc9603c09d6b`  
		Last Modified: Sat, 12 Dec 2026 00:10:51 GMT  
		Size: 170.7 MB (170740696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:62b4b81818ca64c75a5fbed8af9f5d9f0970b505d8aed6c0da02570c863999ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5342729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:acf330c16627c3ff04df5bf79d4c8c7d230a2ec406c40337bcc952acdf2fb423`

```dockerfile
```

-	Layers:
	-	`sha256:536feaee380795efbd7807ea9940dbdb7605192939841b5878297fcb1f58dc3e`  
		Last Modified: Sat, 12 Dec 2026 00:10:47 GMT  
		Size: 5.3 MB (5332013 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dbbf3add03fe4fef9268c1994e6c02d612a082213d2eca4aa1e451c55d682e36`  
		Last Modified: Sat, 12 Dec 2026 00:10:47 GMT  
		Size: 10.7 KB (10716 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:775fc36a88af150c00a0b35797d7757061871fb02884b2df57437f1b512d5522
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **222.5 MB (222520722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6bc79378d6a3e087a4d3088e696dbd3e8819c0933bb8f0279701845710915c8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:26 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:11:26 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:11:26 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:26 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:26 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e64d90be2ba9dcf05530142a57dc02a22e7d3715209d241a69b2a4c78c56372e`  
		Last Modified: Sat, 12 Dec 2026 00:11:49 GMT  
		Size: 169.0 MB (169032928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e18c9629a9bfff48edef68ca3d4c4ff368158f04676c48f7f92bf1edb36980b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5341827 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd129719b9766d5a78dc135d428c4c88a7a214d42f530f2c150ba4fdf46a0627`

```dockerfile
```

-	Layers:
	-	`sha256:42e05fa2e61f91a0f92ce4d666bb7949b9fdd4cbcf28095957cabf377fbb5b1a`  
		Last Modified: Sat, 12 Dec 2026 00:11:45 GMT  
		Size: 5.3 MB (5330983 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3425baed7242dc8c64b0d1e208b10e71b03df6c8103bc4b720c32615345b10ad`  
		Last Modified: Sat, 12 Dec 2026 00:11:45 GMT  
		Size: 10.8 KB (10844 bytes)  
		MIME: application/vnd.in-toto+json
