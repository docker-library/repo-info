## `amazoncorretto:27-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:ed0e2c607acb86767b7d33aff08c520d3f01c93419b133a79946782cf36f12ff
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:58dd6c903ac54561de6195b0cc1415e9cbbf1e789fbb9e774e3db257a41590ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.6 MB (149635739 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a26f3887a628e1f8e4b51459d9a78881f303f01a18186532a986c698e495de5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:57:29 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:57:29 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:25 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 01:12:25 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 01:12:25 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:25 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:25 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47915bfee014ff9d8dd32cc66b6d65e5dd94f14af2d0eaad78ec26d64f845e72`  
		Last Modified: Fri, 04 Dec 2026 01:12:42 GMT  
		Size: 104.0 MB (103991392 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:acc947281153735ecd893a7f2da580b211ed41c90fc8eca95ed34bdbf0b5286a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2963172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79b21cf48e67c3fe17fe957694ce3b4c44b1fd9d5f52bbee4267079510a583f6`

```dockerfile
```

-	Layers:
	-	`sha256:86f391ec590c5d971a9b676a1f132b54dad3df9f783d8442ac4ce520e2ce40bf`  
		Last Modified: Fri, 04 Dec 2026 01:12:40 GMT  
		Size: 3.0 MB (2954219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5c1634b07f28ada94ed94b5c02ac4a35d1da237e8d3a6b05de57089b43368a5b`  
		Last Modified: Fri, 04 Dec 2026 01:12:40 GMT  
		Size: 9.0 KB (8953 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3f871bc2da84bb76d732d58eee5662c999ce5659a51f5aa495aa45af216bf68c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.0 MB (144954600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fd62202852bddf7825fba3261b0a122a8e6db44e62e310fff306a66c28cd7c1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:20 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:20 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:15 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 01:12:15 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 01:12:15 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:15 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:15 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd437a2df2bec197b30d4c703544809ceff05f59868ee2fe1b1d0e1f8db78390`  
		Last Modified: Fri, 04 Dec 2026 01:12:35 GMT  
		Size: 102.3 MB (102308393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6fd886e443635bee681a427b9316581d9a0ef78eb86f27ed0679b8da9701269f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2962582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0edfdac1762b26ae2e1f5f48be6b23cba51d7d0cee59fd155d18645a3fd01f8e`

```dockerfile
```

-	Layers:
	-	`sha256:6142a838ff2935db721712d0727e0be7c0ce6e85cd403657239eb06f9457da41`  
		Last Modified: Fri, 04 Dec 2026 01:12:32 GMT  
		Size: 3.0 MB (2953550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8769da059df1def01da8167ec8bfb8137ac87545aecf9958669c56d8dfbdb7f0`  
		Last Modified: Fri, 04 Dec 2026 01:12:31 GMT  
		Size: 9.0 KB (9032 bytes)  
		MIME: application/vnd.in-toto+json
