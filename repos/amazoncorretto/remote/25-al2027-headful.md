## `amazoncorretto:25-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:48f83b151e0fd65add0ad30000575f1f6be4dc7d488a6691155506919a2bf723
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:280bb6505215d340710f7693ec9238da109910035c7e6d8de7c8453d88121b33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.7 MB (150724727 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e7f4f88a42cf383573ebb5a9f63ddb02e260ddc17f950479819e96bacd6647b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:54 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:10:54 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:10:54 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:54 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:54 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e21df95aaa57280419449ca54414a833b5d359266a90679de5c4feea74a65334`  
		Last Modified: Sat, 12 Dec 2026 00:11:12 GMT  
		Size: 105.0 MB (104959862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d6958f5d6fd479ec422e6a8a4e5a39ba1a62fad1fc61989b149b1173b77a1511
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3173260 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29b673ef6866a427819dcf4c8d1bd76e3bd7ebb19094c0e06ee5d89622ebb9d3`

```dockerfile
```

-	Layers:
	-	`sha256:7ad6c59c99a8fed2ac9895bf9232e4fd8a654cc881e8b684497158908ecfd20c`  
		Last Modified: Sat, 12 Dec 2026 00:11:09 GMT  
		Size: 3.2 MB (3164136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10b9f552c7f74356f393c612a33faa723433691e4d355de40e0e5e5716c61825`  
		Last Modified: Sat, 12 Dec 2026 00:11:09 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:4878e80394d1a982d063a76a0bab09bfb7c49c6a3f6e9355e186cae5dd2bc89a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.0 MB (145975485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc49f71b60efbee3091811b56cd53fb02329c13fcc00f5854b08717d165586d3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:55 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:53 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:11:53 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:11:53 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:53 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:53 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9dcbc7fdde0f7d5c08f5a82efd350cd17107e950e28c54717b33436b02c4999`  
		Last Modified: Sat, 12 Dec 2026 00:12:12 GMT  
		Size: 103.2 MB (103228981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:286d5433f891f627738dba5307bcd14e697aefc78fb6dea350a7d8128f3607f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3172678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a374144f46cb5cd5f112845a1d05fe98eeeeb3559a28559d3beefe78a327a852`

```dockerfile
```

-	Layers:
	-	`sha256:2059a830e4c480319147cf90d2ef592d82a58218a2d9d4d4f50cdc284ade6f78`  
		Last Modified: Sat, 12 Dec 2026 00:12:10 GMT  
		Size: 3.2 MB (3163474 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f44ab4597d3f3dc83a6ea1a8317a5c602e6c5814419b55a6d857a5c3cad3d8d`  
		Last Modified: Sat, 12 Dec 2026 00:12:09 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
