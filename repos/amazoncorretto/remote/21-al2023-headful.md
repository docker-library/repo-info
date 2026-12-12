## `amazoncorretto:21-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:88bf4c94a0f7e876bbea8b778a494ade148413b2cab084b6ddc683d6597ee7b8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:72cbcd78cdd051cf8d1b025adef21addc1a85249f203440502a8208c6ededd16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.9 MB (144867502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2921aaa6d06d54c8185980c67a3dafbe713b9dc37d3f74202c576bceea2ebdf2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:26 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:10:26 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:10:26 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:26 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:26 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f9b910f14b84962231ba4be7a309b25775d9f9e837b3a49424e1b7f5e8c3274`  
		Last Modified: Sat, 12 Dec 2026 00:10:44 GMT  
		Size: 90.2 MB (90243611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:be77b710775e54408feb830e50d3aba6901a1ce44bb77f0078ca9231932680f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5233700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8bd57b16a867b95329232b15c37de93bc95f063d37fd667a07aaa2d3201c5d8c`

```dockerfile
```

-	Layers:
	-	`sha256:42530b3e72d92950e51dcd343fa454fb9c72739ec4dc5452d8033972d6ca69ab`  
		Last Modified: Sat, 12 Dec 2026 00:10:42 GMT  
		Size: 5.2 MB (5224269 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e5c577cf3e3a417f4fb0d129ee1ee1145cea083f368afeedf6c21c3570c71bf`  
		Last Modified: Sat, 12 Dec 2026 00:10:42 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:2e7e1c6353fa250dc5a27f5df4890a87e0a3cb18cb9f3e8999a2c75ec4d3b39e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.9 MB (142867863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66edad89aa5de0d8b2c3cf9af75b3c108dcc3ebd3fb9310564e745e6fc784d9a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:29 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:11:29 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:11:29 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:29 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:29 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aae56b4cff2687a0a16d1ff715ba29866b588f21821f66549ccf9b10ff871e33`  
		Last Modified: Sat, 12 Dec 2026 00:12:02 GMT  
		Size: 89.4 MB (89380069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2cb77fb247e12eb1489c8a23072649545895f3144c8077bdc45dd00c5013c9b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5232598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d92ed14161db047421a65d7c041551bcb175d8561abce92c3ef2d759c58a281`

```dockerfile
```

-	Layers:
	-	`sha256:f79541380b5591864306c20e4b8efd0a4f5d60b83b4c8b0e5fe43c54da4f9ece`  
		Last Modified: Sat, 12 Dec 2026 00:11:55 GMT  
		Size: 5.2 MB (5223075 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:961f2ff01154e33fe7069425d6a8586c850519a53792505304debccb42bfbd6b`  
		Last Modified: Sat, 12 Dec 2026 00:11:51 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
