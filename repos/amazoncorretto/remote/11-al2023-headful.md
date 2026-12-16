## `amazoncorretto:11-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:0d27f60f841fcbd2fd7818c27d191c0bc67e3cd6dcc2ca9e9e94bab5a33bec58
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:35f7efba87b81774785b912eae8290ee202007f960961818dcb3b4e689f88edf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.4 MB (131413704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3cfafc05d0ef1e00f6d41558c5429e5e5548e24ef2098330cf373824422f95b3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:04 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:04 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:04 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:04 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf40b726675b8eb797400e236420ec4b3aeac611a18851e13e2ad8121112efb`  
		Last Modified: Sat, 12 Dec 2026 00:09:19 GMT  
		Size: 76.8 MB (76789813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9bfea1a75a69212ae1bf35b6bd33e9f5b2c747553c94ae4aeb6fdbdbbfb2c95e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5245030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07ab97437636653c573a6b7898e82d26b8c4857ead708018e85fd8e28a46c9b2`

```dockerfile
```

-	Layers:
	-	`sha256:4e6bd5d09898499f2af9a51b56adef46485241385936cfddf7ffdfecc2be06bf`  
		Last Modified: Sat, 12 Dec 2026 00:09:18 GMT  
		Size: 5.2 MB (5235747 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef343e3b3156ab66a193dd708ba4cb3e9e26b0da410f606588a9b29a9fedf409`  
		Last Modified: Sat, 12 Dec 2026 00:09:17 GMT  
		Size: 9.3 KB (9283 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:2fbd1400573b2b3c56402c10885c5428d0f0126c011c5eec30e75f7be7c12fa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.6 MB (129556860 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:468932f17bf187292aed1bda2dc62c56309b84c0322f35fe89db12ad8fb71860`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:34 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:50:34 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:50:34 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:50:34 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffdfdc636e5d6cafe8997e620626a1865095b0c066bde24ac11933f4c951a06c`  
		Last Modified: Wed, 16 Dec 2026 03:51:18 GMT  
		Size: 76.1 MB (76069066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:257ccaa80491dd5ce96405e1dd6e6bff4af2e3a455e4a648f5f4f7053ad4c1cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5290551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a03c0b928a5eda463d853f8d6f3e98c60a0fcc62043693260260272162af380f`

```dockerfile
```

-	Layers:
	-	`sha256:9cb62fc6791114b59d786ed67ecd6c9d291356717d168b574e990d30b5d45a68`  
		Last Modified: Wed, 16 Dec 2026 03:51:16 GMT  
		Size: 5.3 MB (5281174 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d9278b558b1c01dcebcdd1ad21409abedd9ebe9ba962af53ec04d205297d88d3`  
		Last Modified: Wed, 16 Dec 2026 03:51:16 GMT  
		Size: 9.4 KB (9377 bytes)  
		MIME: application/vnd.in-toto+json
