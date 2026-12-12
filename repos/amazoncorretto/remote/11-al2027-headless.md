## `amazoncorretto:11-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:7b190e64bdecdd19f5f0486ec8d634984157572fdde23a36116c4ccb2e608a8c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:dcdbdce6b10e23ab5d2dd57ff65f3b76ef4874f0905f752332d89fa10eb22918
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.8 MB (120757184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:986af9e6fd05a87a6da11a64eb9972e1a9ca56757a3580cf14c2a2bf5b7259a0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:08:57 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:08:57 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:08:57 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:08:57 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:08:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fa666311428ced17ac1f0774bdeb61dcc4924113a26ec5a75d5b85cbb67253c`  
		Last Modified: Sat, 12 Dec 2026 00:09:12 GMT  
		Size: 75.0 MB (74992319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8da17a98dc4ba191d8a4ab4077897824c269ab241bccbe1f6396e34ac9375462
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2968522 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:308dc4c214191c3d9888212ea5fcbda335964c1fbc1c5274570f203b5c82da15`

```dockerfile
```

-	Layers:
	-	`sha256:da428ef186beee2130053d45ba2428b376f3bdb332b4385f9fc355e8cc7547a2`  
		Last Modified: Sat, 12 Dec 2026 00:09:10 GMT  
		Size: 3.0 MB (2959665 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:684fd0ebbc27962a7e56c06af672f830a7b12da16d4186f51262329858c8f515`  
		Last Modified: Sat, 12 Dec 2026 00:09:10 GMT  
		Size: 8.9 KB (8857 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:36be1cfbf830cfc7d71f7f6d0e50e0e0ff47c0d49308e83313d7def4a6b60e55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116461112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:952c917df440cd25ade50dea436ee178584cf50a566dca3bc7e4003ca320d1a5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:55 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:54 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:54 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:54 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:54 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f027e414a45ebefc7986a25862e32b9eeb6b0ca085cc051f9768150f4c74411`  
		Last Modified: Sat, 12 Dec 2026 00:10:10 GMT  
		Size: 73.7 MB (73714608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c8d10c191bfcbb198f838bacddeafe7c1f9822fbd350ed6eedede0fbe5e77032
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2968755 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7265eb3986c9586bb2129b7b9ac9c6b6d14bc79e77219cf37d181282b361d001`

```dockerfile
```

-	Layers:
	-	`sha256:cd38ea7f38017a921b9e32c466015bdf0c50af5918752bcdedfd2ef5349004dc`  
		Last Modified: Sat, 12 Dec 2026 00:10:08 GMT  
		Size: 3.0 MB (2959818 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e333dee9e3d13ea128911db0c92a2078c0b6cac077afac0e24dc364616da897`  
		Last Modified: Sat, 12 Dec 2026 00:10:08 GMT  
		Size: 8.9 KB (8937 bytes)  
		MIME: application/vnd.in-toto+json
