## `amazoncorretto:11-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:80301f35b79ccc3197372e2bfaaf4f66baedcc002a96484c433904b165b344fb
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
$ docker pull amazoncorretto@sha256:59c416ae01a3f51f6586509ec5dfc93de3f64ed19d15e658638111144b653d0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.6 MB (129556917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7295e778ef3c76d0f11250b34046cc02130cbdfbe0849ad099a7b603790ca2e4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:11 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:10:11 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:10:11 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:11 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de00e2e5563a13e97ac7d3ac5af76f91d9cdb3596534562a647ecf08051db885`  
		Last Modified: Sat, 12 Dec 2026 00:10:28 GMT  
		Size: 76.1 MB (76069123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a269e9231efe7d8d788de642e13195049246985154d030755ed699b0e0b3a13e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5244757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff58525e06d87c068784effaa85a02b2c3036930b12ffdf3674d100299ed0079`

```dockerfile
```

-	Layers:
	-	`sha256:2d67d466231dfedbdb278ce3a8c90d41433ac570cb011ac0a884e3bfaad13459`  
		Last Modified: Sat, 12 Dec 2026 00:10:27 GMT  
		Size: 5.2 MB (5235380 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:98f3167ef9f4b1f869d9bf4da9036d7778aa57ebbdc6332e83ec06402325c126`  
		Last Modified: Sat, 12 Dec 2026 00:10:26 GMT  
		Size: 9.4 KB (9377 bytes)  
		MIME: application/vnd.in-toto+json
