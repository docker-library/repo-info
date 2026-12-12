## `amazoncorretto:17-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:7e78aadfacebba2bf09c26242776cc9313e4653d55e73620029641f7c5832f10
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:7a1849177062eeb35aea33845f52324780313902586a30041825c5645e572411
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.4 MB (129439162 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d6953447390adc2bd3e5ac0de5a9afa820560e3742c7c51425354f262363560`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:37 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:37 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:09:37 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:09:37 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:37 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76054361fb8e94ea425a7d061ad8f39699052f7eddb517e3564dfa7d5ba9e2e8`  
		Last Modified: Sat, 12 Dec 2026 00:09:54 GMT  
		Size: 83.7 MB (83674297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b856edccee191198adf307417eee662a5a69070926c3bc59f847a7e2474ebf7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3161698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3237bcab2a9f537902edf5b27b1d112cfe16e9c1c3f9475bf0248586f8db827`

```dockerfile
```

-	Layers:
	-	`sha256:b1e006061a34b0e8619909db038e059eaf9fab2e5fca0797ffad61ab82c1dcbc`  
		Last Modified: Sat, 12 Dec 2026 00:09:51 GMT  
		Size: 3.2 MB (3152571 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:35de8f1933fab6909a5cfd41fbc9c6f7660d7955acb0aff3655ebcc377f6a64f`  
		Last Modified: Sat, 12 Dec 2026 00:09:51 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:81e5424e9389efcba489fc7fd84c78356190aa77943c57aefb805f8c4b723792
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.3 MB (125313705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a438b5ac9dbecbfdcab5e1665af0e53b0c8a327790e4ad8006ffac127f1e443b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:55 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:35 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:35 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:35 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:35 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:35 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7ead2c78769d095de40730044e16df6a2a9d5dcb682b14773a6aafd13761647`  
		Last Modified: Sat, 12 Dec 2026 00:10:53 GMT  
		Size: 82.6 MB (82567201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ebe72ab5fb5ca5dc5c3433d84435562a5c8b58788f0eb59de2d0a85ca0383d75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3161105 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:994b6e8fdebdbcc8d1e24163849e803dbe8d8d959173eabe76fbb8beee93e55a`

```dockerfile
```

-	Layers:
	-	`sha256:b053335ebb0bbc3f117fde85340e87795b4860cb5bac2abb8a1f01767f931fde`  
		Last Modified: Sat, 12 Dec 2026 00:10:51 GMT  
		Size: 3.2 MB (3151898 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3527fc5990b4b68b9d0c63d430e3af59f9a6f75f98b4bb0309acc32903fb3c0e`  
		Last Modified: Sat, 12 Dec 2026 00:10:51 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
