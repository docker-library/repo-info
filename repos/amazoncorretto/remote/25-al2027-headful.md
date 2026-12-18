## `amazoncorretto:25-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:41b462f37409358415c6e5fa570c1ee77c31fde2c3fec860e68992c64d14f559
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:467c46daf7f6e8650cac304be1ded2088748b47e4dc4af26556ec8dbe8183733
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.7 MB (150718795 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7150ff79b77e0a6bfba6dfe3f17fed97de44fcac2d00ae86b67c28e7f054bd81`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:43 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:43 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:31 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:31 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:31 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:31 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:31 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:68919e20c69c94f869c1fda3630cd21758dec14176dd344ef1d5a67fd50b8627`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 45.8 MB (45760057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ee142b0ea12bce4794b8a0eb88eb049a4c092b10ead25ecf5e747f658071ceb`  
		Last Modified: Thu, 17 Dec 2026 22:14:14 GMT  
		Size: 105.0 MB (104958738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:fd96f11ba08697092928afe7578ce2653f75d68cdc791f1e87b799c2c3c5d75b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3195970 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58e0a6c22a1372a88c764da5f714d3981f27fa0f976bcef4d1c86cce013ef823`

```dockerfile
```

-	Layers:
	-	`sha256:60b961ca74e697844807709f326c0eead663ccc69e24d8f38e9c93e0401840e8`  
		Last Modified: Thu, 17 Dec 2026 22:14:12 GMT  
		Size: 3.2 MB (3186846 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5380f5d5c7b14478e7fa0964b555d37af9b8a784fdd340232be56fb8619f8dd7`  
		Last Modified: Thu, 17 Dec 2026 22:14:11 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:c0a210ccf453de84c21dd342eb8811f177b835928d1076f40e1f7ac36b6221dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.0 MB (145983973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9be75d1ab1f2415caae8dfa13783e1dd1ccf76c1d8191bc43c5c01670c2bfd80`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:42 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:40 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:40 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:40 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:40 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:40 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:b7a18cb321c0448e205c261cc482fc72438008c533492a02da52c4be08f13418`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 42.8 MB (42750477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15787176ec561dce71631404c01a113b3510ae4ddff5b54d73a3d250363eb973`  
		Last Modified: Thu, 17 Dec 2026 22:14:24 GMT  
		Size: 103.2 MB (103233496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7e731413bac27cbe63cd2e5a517b68bddeca18e3baec5bdc605d088f7f91f1c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3195388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0487f4782498bf8b2e9fc7092a8e466ca5d8403db81508a95587e7dd5ba83a8`

```dockerfile
```

-	Layers:
	-	`sha256:c80525967e5e180b77beced1847f65cee618f418b0733dfe05c85552c5fba396`  
		Last Modified: Thu, 17 Dec 2026 22:14:21 GMT  
		Size: 3.2 MB (3186184 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:102a886b88d155920fa0d46c3422c7451af1dfa54da4edeb13a00819bccc06cb`  
		Last Modified: Thu, 17 Dec 2026 22:14:20 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
