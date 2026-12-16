## `amazoncorretto:21-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:abd6a1342f3e70f1f6f3d02461fe3e24f7586cfeb12868b48d3c716ba2627ec9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:2f3203c1014a52ccc0077eed6055d5b26c03c71dd48e50a94294985a1bb14f12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134201865 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b24ee5cd520ee85e534790ad06ff119727ffe12e50a545b54c6a00f773781b69`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:23:26 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:23:26 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:23:26 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:23:26 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:23:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a6f2e86c293c0870ea3f190ea0b75561d1f863cba846611bbaec140e9a265cf`  
		Last Modified: Wed, 16 Dec 2026 03:24:10 GMT  
		Size: 88.4 MB (88437000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:528aa0a416c92f6515b8c74cd1399befe5bfb42cc90879e7092887707a0c09ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2982890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63a2fcf470204301f9e3da737f7d2a5f78539f0cf0fb5140f986a60d68aa46eb`

```dockerfile
```

-	Layers:
	-	`sha256:a7a04067b30a98b3497e7b1fd73de7827a01b257a8f9603e0518b586d537863a`  
		Last Modified: Wed, 16 Dec 2026 03:24:08 GMT  
		Size: 3.0 MB (2973936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:950144f584225aaad9374964ce2e603dd262add85e37b1df8a23d4c28bdab5a9`  
		Last Modified: Wed, 16 Dec 2026 03:24:07 GMT  
		Size: 9.0 KB (8954 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b45a2451764c1861aae56f1fdb423ed7008ef5bda2e26ea2eca778a3de0c8821
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.7 MB (129733513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:221bc1d9deafc8b4bf697b8e37b2a9114e71a33f55759c169b43031293689f94`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:52:35 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:52:35 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:52:35 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:52:35 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:52:35 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:52:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed009056b3fdcf5e8452f5781cbf2dd0570b0e345fb68cc4cafa954de47a0e45`  
		Last Modified: Wed, 16 Dec 2026 03:53:22 GMT  
		Size: 87.0 MB (86987009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:87e5ed52054d2bb19f2fd12febcb527cf837f022067af0c940d9ffaac92da274
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2982298 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6c39c20aed4f922be870c571361806a7bb3c19a7cb420ceaec9dbd26407ad74`

```dockerfile
```

-	Layers:
	-	`sha256:a1529606731bb449092a44ac5c16a1e2531953a54a660d8fa747ba1c5105f384`  
		Last Modified: Wed, 16 Dec 2026 03:53:20 GMT  
		Size: 3.0 MB (2973262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:463e330234bcdd25df1c68094ecd671292179ebcf4d77b976d6455656ba4cea5`  
		Last Modified: Wed, 16 Dec 2026 03:53:20 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
