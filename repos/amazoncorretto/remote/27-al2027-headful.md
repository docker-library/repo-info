## `amazoncorretto:27-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:1fe459d7d45e300492d3debb57ecd9bf7206cf00207eacea4d7a30c5f10162d3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:8a71757ae2eba3f8248972e00886556a611e4e5e7bf6879c01b065069b15221c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.8 MB (151812867 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef73c20ea95f822666ff167d74cfb1611f967aa2920f080cb7010d097ba68eb6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:57:29 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:57:29 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:32 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 01:12:32 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 01:12:32 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:32 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:32 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3ed5615654ba4bf7e6ee691308beefc6a1b8774a61be9d2a5065720fdbfac17`  
		Last Modified: Fri, 04 Dec 2026 01:12:50 GMT  
		Size: 106.2 MB (106168520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a4ccac7831b813285cab55ddde9ebb0bf01afb95fbd52d5f553662a5269c15b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3169354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa95339db1498bfb2210f42235ff8c21833da3651c3b3416cec466fe6f5ec706`

```dockerfile
```

-	Layers:
	-	`sha256:6f5f607bf7e01fd958c128428078e8c6278c759faf7c567c40663981074ca5e4`  
		Last Modified: Fri, 04 Dec 2026 01:12:47 GMT  
		Size: 3.2 MB (3160231 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c7d687b490bf3c0c1a74fba28bda846cf79d02ba610de17db748807f9ce6a908`  
		Last Modified: Fri, 04 Dec 2026 01:12:47 GMT  
		Size: 9.1 KB (9123 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:eb99c0f845d2b6e7d58a0945ec140c1adc1229755d403b1c7fde5c878746671e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.1 MB (147110332 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2c16627084f27b60094d419fe466c867b23e8b4ec64448b49534df8b5d7ba67`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:20 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:20 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:16 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 01:12:16 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 01:12:16 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:16 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:16 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:16 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c46687e4ad312eb81c122301564e604e45cf09f588fb9e255e00b269aede7f55`  
		Last Modified: Fri, 04 Dec 2026 01:12:36 GMT  
		Size: 104.5 MB (104464125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e6b99f8fc0ddb3b7c5e2608ed5a686274287641e8d233a7da74004a8738e96ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3168769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da5f4e46e8c7d0573498301d919313ff2dc0ba6db9cb1951a52f87cce72a4021`

```dockerfile
```

-	Layers:
	-	`sha256:50320faa7d3df735a01d53eed44d0685ed25c6c4304bfd9784e8992de5fe9385`  
		Last Modified: Fri, 04 Dec 2026 01:12:33 GMT  
		Size: 3.2 MB (3159565 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8012f93f1c7a43e21ac9bcf8871539c3764061d71ba54b4860e882439f82f0ee`  
		Last Modified: Fri, 04 Dec 2026 01:12:33 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
