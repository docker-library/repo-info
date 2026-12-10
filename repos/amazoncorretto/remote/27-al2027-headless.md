## `amazoncorretto:27-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:2923c9458ed02929f3b0499e557d7740b81a2a24fe5f77e1294f69ef3409bb0b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:390060705dce19fd82da561034bd681326bdfc0187e6285b667d0b4a61f517ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.7 MB (149747844 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db137c0c05f383ac20f1a3cbbd7d0a82b01225a6f7a1b3f55a9e6c4171cf1594`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:59 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:59 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:46 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:46 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:46 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:46 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:46 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:8b3ed307b79e0a05c0a30ca04bbdbc820d48adacea830f2f594b5e487af2d0e8`  
		Last Modified: Tue, 08 Dec 2026 13:16:01 GMT  
		Size: 45.8 MB (45767043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ec5226c9980c03b44243972536d8d5b22f9ec7c2ad0e0d267207f65bdf4fc28`  
		Last Modified: Wed, 09 Dec 2026 22:13:04 GMT  
		Size: 104.0 MB (103980801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7e982264f4255980ca0da9c6a8f8dcf4d8cbd0b2270d4519f17870065561aa21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2963800 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2bdb0aa6373d625b72241b02a1a359df273753d4a06a17a5eac5a4049c0838e2`

```dockerfile
```

-	Layers:
	-	`sha256:8f9fd8a92f3df4b7325d3665a3fdb43107b7dc6abb1aab2ad05fcb2408b73482`  
		Last Modified: Wed, 09 Dec 2026 22:13:01 GMT  
		Size: 3.0 MB (2954847 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4fc255b7e80b8b525b66292f370d67c7a792631a4275e126acb3c3a7620c3947`  
		Last Modified: Wed, 09 Dec 2026 22:13:01 GMT  
		Size: 9.0 KB (8953 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a3fb81f14e4b641c29b516f5a6849c2ed7bccf5ae4982d916f36ca3210c972fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.1 MB (145066068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:460ccb58c3807067c04e3ce2fc47d64d4861310077d2962636288e10fc307cea`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:56 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:32 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:32 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:32 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:32 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:32 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:747cd9aefb981b3d41820377b44fc0d61a953ac40f474ecc13482a4fc22e8102`  
		Last Modified: Wed, 09 Dec 2026 21:49:08 GMT  
		Size: 42.8 MB (42763068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5223a7c9d097ff71a368dd58f697ddaba1d8fdd5a2f040b8f3f91eccc2aea082`  
		Last Modified: Wed, 09 Dec 2026 22:12:50 GMT  
		Size: 102.3 MB (102303000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:893b0cd6579cb319d233258ce91c10751b47dd71e19c31bf889e7bd19519eed1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2963211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdea678c1a890732e6c8e0253e0f3fc031fcb99b57c7717b42177d13960c8683`

```dockerfile
```

-	Layers:
	-	`sha256:27b8b89dc887aada920e048e99847155a2ba9f6a4c9957d3665747ca0d3d9ac8`  
		Last Modified: Wed, 09 Dec 2026 22:12:48 GMT  
		Size: 3.0 MB (2954178 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6e631150ecf9ada89f3c3f38f60f2b3cf34cd9d1d05d967c1416281e2456e02d`  
		Last Modified: Wed, 09 Dec 2026 22:12:47 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
