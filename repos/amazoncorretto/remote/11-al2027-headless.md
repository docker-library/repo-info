## `amazoncorretto:11-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:c06658d21b26e9dc8faf893d12e6a3725345ecdf738ae3c32dc2338c1a3e96b9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cadd0f6792d53199429fa11fe4aad4b9b272f74d853f50773b65c0ad92d9acbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.6 MB (120646069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e074ef069546f329a3894b4183ac5b527b9c51bb93b63ca0201922eaaffcd28`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:27 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:27 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:36 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:36 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:36 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:36 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36ac7623806649a769e5e1c08a2d1f0fd2001ad53d29d84005589f19454a7829`  
		Last Modified: Fri, 04 Dec 2026 03:09:51 GMT  
		Size: 75.0 MB (75001722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8910a1e605957cae797eca349859720e62f0e6033b2b425d272ebf11e0d4630d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2967894 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3620cc8f1e330d623d3580e8a8329fec39d63f5dbb8beb4552411e9cfd9bb473`

```dockerfile
```

-	Layers:
	-	`sha256:51d04392934ed72dd9e368d78b5bad1cb01e41316a05b536eef47ff3417dbee5`  
		Last Modified: Fri, 04 Dec 2026 03:09:49 GMT  
		Size: 3.0 MB (2959037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:563dba1613602faf84a6556ae14b508c98bd8571ce61df9d33bc1918efa8ce4b`  
		Last Modified: Fri, 04 Dec 2026 03:09:49 GMT  
		Size: 8.9 KB (8857 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:5144fe30150098f9b581a80202d6a69e7e6d9372f90f2096fc7b3e36e541ea2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.4 MB (116366629 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98ee5d51e8f944d79b278a3bfdd6d4a6810bf19b4849c2d11701ec3b7afeb0b8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:35 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:35 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:43 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:43 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:43 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:43 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127c014071a5b4c531dd3a678c396f04d827b0bc176a9b4c2fb75ec1da9e22c7`  
		Last Modified: Fri, 04 Dec 2026 03:09:58 GMT  
		Size: 73.7 MB (73720422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:060ad058845cc7b25dd697d234c93ae4869620bbb4a63b075f8b2f1e4fb31b1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2968127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:716aff07b5569d9eed2ad09a614ed9d43d9638b05b3645770530477d995d6bac`

```dockerfile
```

-	Layers:
	-	`sha256:820905180ae23cd4ea8c09bcace6722747cd1c21f39f62fdb1a113c06c60242f`  
		Last Modified: Fri, 04 Dec 2026 03:09:56 GMT  
		Size: 3.0 MB (2959190 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0aa35f6a3c9e01038253665012cd3214fc3538ad42877013d58bb8ff2fca9524`  
		Last Modified: Fri, 04 Dec 2026 03:09:56 GMT  
		Size: 8.9 KB (8937 bytes)  
		MIME: application/vnd.in-toto+json
