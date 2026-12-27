## `amazoncorretto:27-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:8536c23404a8158df3353785dd60699370cd7754fdd9e1a0ffe2d53e86d8681f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:be8185282d10fa2093b0a1b7bc05c5dd65a68e88d30b3b754bbfe804c23d0ee2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.7 MB (149744260 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58392e1234f5ded7a9c126e91f5dc99ff566b2e1011b919e7b0288c96390557c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:04 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:04 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:24:51 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:24:51 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:24:51 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:24:51 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:24:51 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:24:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:9888c9cbdd96cc6ce836d99dd5b116d61a59b19b9461c38d27c9aae862c6f804`  
		Last Modified: Sat, 26 Dec 2026 23:05:15 GMT  
		Size: 45.8 MB (45758768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71a34993471529d78c61f6acdabf1de55a3dd071054bd841e6e2ada9a6a5c2ef`  
		Last Modified: Sat, 26 Dec 2026 23:25:30 GMT  
		Size: 104.0 MB (103985492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9a3c495f7bea0e358f32e1eb3e459d6209d35b99b73dced23e9e8fd2d35318ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2981900 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5cf3b2a0ee4d4f8bbd452c5623b0b7e0b0e944eefad12ddc0ce9b185927ce64`

```dockerfile
```

-	Layers:
	-	`sha256:c88c24f957a5eb64f253a75b44190b2be5d2db9c2a0f77c086b5c4629d2307cd`  
		Last Modified: Sat, 26 Dec 2026 23:25:27 GMT  
		Size: 3.0 MB (2972949 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c79dcd1b924866edc47bec32e1ac3d9c7d8617c074e7bb92bc3a359626491e6c`  
		Last Modified: Sat, 26 Dec 2026 23:25:27 GMT  
		Size: 9.0 KB (8951 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:70b86368f80d6ac64987b859b465b993efc828389d4a18366fcbedc2d0f52327
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.1 MB (145060442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:406ee4edfbf6b9f57679a89877eb0e6cfdae6aa20525132fd6003e06e3467edb`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:31:36 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:31:36 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:31:36 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:31:36 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:31:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:31:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:f7f2a8e07b6405bd2c2f71ae4672bc0e3b3838cb1f1f3b330eca4d53568d7acd`  
		Last Modified: Sat, 26 Dec 2026 23:07:23 GMT  
		Size: 42.7 MB (42749530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6fc79b6cbb02ee6b9e4acbb0d29399f2fff9744d3e7b9f8c18c46ed3b9fb8cd`  
		Last Modified: Sat, 26 Dec 2026 23:32:22 GMT  
		Size: 102.3 MB (102310912 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e3c7b667ecc01c4f82b2858f1d794846c4d48ac3f70ad0958b00341a53ed20f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2981313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:173ece1113181a380b067f54a68054644d24c399e734fc5d7ec1a196f86e4db3`

```dockerfile
```

-	Layers:
	-	`sha256:74e0268a5bc67830b911a164d283132704cd18423899be9f44dc77cd1ae8b372`  
		Last Modified: Sat, 26 Dec 2026 23:32:20 GMT  
		Size: 3.0 MB (2972280 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:908d2f74a755b320ad6d1fb6fa7020ba4bc76f30e23033918b8ef5475b3a5149`  
		Last Modified: Sat, 26 Dec 2026 23:32:20 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
