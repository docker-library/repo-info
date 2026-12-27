## `amazoncorretto:25-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:2d09499ee56b9eb3072ec407a3b3367502cf6bd7dec814c17ddb8c5829a76e6d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:3168cbb6e76a73b79cdb3487419c2afd263cba8bdac4fe1214bc843b0e97adc1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.7 MB (150717772 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89863f654b2222c9b58f498b836aa432d7f7fad8a3707ef0cf8a7148b2d7de68`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:04 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:04 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:24:08 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:24:08 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:24:08 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:24:08 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:24:08 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:24:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:9888c9cbdd96cc6ce836d99dd5b116d61a59b19b9461c38d27c9aae862c6f804`  
		Last Modified: Sat, 26 Dec 2026 23:05:15 GMT  
		Size: 45.8 MB (45758768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7a14c51cf7525b636ac9f23ddd3a14cd49ba602d9cf85c0745b0c7632bf12b8`  
		Last Modified: Sat, 26 Dec 2026 23:24:50 GMT  
		Size: 105.0 MB (104959004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7b3d8af672af45bfe83f9310d97da567eaaa02bb484afed00ce536e5ffadc800
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3196747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d08d11f30e7ee42368251f2545e865b3fcbe1d49afcc05d72c2a61d583ec65df`

```dockerfile
```

-	Layers:
	-	`sha256:218e71daf8ab6b91cf3e44e91848affd22a5917fa79a70b883d142102eeb1b33`  
		Last Modified: Sat, 26 Dec 2026 23:24:48 GMT  
		Size: 3.2 MB (3187623 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db7578ff26e387a2dacb927a58b2961c8fbf08db6ab10d7a825dacda67f79eff`  
		Last Modified: Sat, 26 Dec 2026 23:24:47 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:d00ed324a9fd8dff3e9a59005c7f165b7d275cdf0583d1bc23012c4018254420
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.0 MB (145985174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65ef37e8aeae4c7011e4f4d46ac0d4d61f615cf1b0b2345e48d523aeb701c464`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:31:16 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:31:16 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:31:16 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:31:16 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:31:16 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:31:16 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:f7f2a8e07b6405bd2c2f71ae4672bc0e3b3838cb1f1f3b330eca4d53568d7acd`  
		Last Modified: Sat, 26 Dec 2026 23:07:23 GMT  
		Size: 42.7 MB (42749530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a2feafc41cd1a5bcb32f81c6ea5673d13578defb65bcf5c16c54160caf62ab0`  
		Last Modified: Sat, 26 Dec 2026 23:32:00 GMT  
		Size: 103.2 MB (103235644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6437c7daac9645a3a9c8b0216260026f30e1bb01870853018e9fb6b52b52bdfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3196165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02a397bd82e05ac7f89e473cd684a6cce10ead2318e5c21eeb7d7d9d2afb4d36`

```dockerfile
```

-	Layers:
	-	`sha256:bbcccde5b3a80fe03266b924620ac25a52398bd19a43f4df2bd90e54ca892ba1`  
		Last Modified: Sat, 26 Dec 2026 23:31:58 GMT  
		Size: 3.2 MB (3186961 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a409b19336af7712fc79c1532c0d857becddc15fe1615aeeda7fd42057278ca`  
		Last Modified: Sat, 26 Dec 2026 23:31:58 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
