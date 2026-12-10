## `amazoncorretto:21-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:079b392fe4b0e40d41af28aba0940ba905d6208483d8134c2aad632ae5b4f130
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:27109278051819b85d8b98eb8a6379d13de99612bf4fd6a786f59f82692ba515
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134202621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa8ece2cd006bb1f4d37063e1134cf783ca9584ae6db4e1f3cd78b1584120248`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:59 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:59 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:36 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:36 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:36 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:36 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:36 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:8b3ed307b79e0a05c0a30ca04bbdbc820d48adacea830f2f594b5e487af2d0e8`  
		Last Modified: Tue, 08 Dec 2026 13:16:01 GMT  
		Size: 45.8 MB (45767043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49fc12aff3d4753f44c0a79f83cef27c417880cce253a2d2797fc6ad6f468ba5`  
		Last Modified: Wed, 09 Dec 2026 22:11:52 GMT  
		Size: 88.4 MB (88435578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6d3259f9ede59b4b1ff595112f45889264b08e3362417fb0226f3f21a7f728ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2957139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9baebac7fd9f3395984796bc934736b02b1dbb1f30be1a0570b1d4d8d79b9d7c`

```dockerfile
```

-	Layers:
	-	`sha256:4e0b0358a46a7297927fe1b000e8798d9cda06790e8a5742adacb74282b4817f`  
		Last Modified: Wed, 09 Dec 2026 22:11:50 GMT  
		Size: 2.9 MB (2948183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dd3401e91e4b40037b7308d7053ff8a20c1b8dc438cbabb2d0078c74ed0a1e2`  
		Last Modified: Wed, 09 Dec 2026 22:11:50 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:2b3e13cb4b0b421c5db7645b217017c80ff5278c74830a37b276a7c8e105a2a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.8 MB (129750645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ef038c633a0815ccf2b3678e97dd4f1a94ac2c299aba78f98e79d5245650312`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:56 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:26 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:26 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:26 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:26 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:26 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:747cd9aefb981b3d41820377b44fc0d61a953ac40f474ecc13482a4fc22e8102`  
		Last Modified: Wed, 09 Dec 2026 21:49:08 GMT  
		Size: 42.8 MB (42763068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b28258c47b8eb7affbc1220b39959306bc6deda0405261be938f36ab27ad9cdf`  
		Last Modified: Wed, 09 Dec 2026 22:11:44 GMT  
		Size: 87.0 MB (86987577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:4c7c495100c4a231787325c783f9bef152a68a187870765aa3f73e484d12d57b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2956545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1809503bee3cb99d5af623aeb8ef03732aaa07a4ec580afc8873272bf598202c`

```dockerfile
```

-	Layers:
	-	`sha256:de591f4134bbafe165b134fb469baf70362c0277e51bc9fdc44a1ee6e4a2760a`  
		Last Modified: Wed, 09 Dec 2026 22:11:42 GMT  
		Size: 2.9 MB (2947509 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17221757bd2789e5bc848b0a7e6ed96b0727e7c954c40c9dd0a2fac6b735255e`  
		Last Modified: Wed, 09 Dec 2026 22:11:42 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
