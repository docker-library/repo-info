## `amazoncorretto:27-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:73459f9010a6158cc2c0b210bd9d046bd70fefd663156f55791566b4268a6d94
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:205869c6190aafd3539f9320f4e1c13f2a221934765c83f140d7b32bad6bc244
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.9 MB (159863878 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccbec95dd0372fd0ab5346c3fc8d92cf54b65fb0f039ef1c5984eb533cb5edbd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:12 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:11:12 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:11:12 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:12 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:12 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f5ca1006523529f974200c4526cefb46844410a4a64f8eb02f2fe8afe547ba0`  
		Last Modified: Sat, 12 Dec 2026 00:11:31 GMT  
		Size: 105.2 MB (105239987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ae49271ec298b5412f60e61cae7bb6b20c81c4258c2a0c2f6e06f7969b3f5dcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5214759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e82c84c4f4f09c261e504957552764810251a0304008bb6d34dd84ea0d39dfd3`

```dockerfile
```

-	Layers:
	-	`sha256:f0c8a32609df50effd9354db970fa6334b04a170e947d711d0635de8f4f9730f`  
		Last Modified: Sat, 12 Dec 2026 00:11:29 GMT  
		Size: 5.2 MB (5205504 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0df12c5b5879b11e013af7b09130ff9663349f9863bff5f9739541048ddf05a9`  
		Last Modified: Sat, 12 Dec 2026 00:11:29 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b2106b74ddd7cba95b2e79424cf6e23a87820a4528901cd978e245436da54b9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.8 MB (157782992 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46aa8e73202f2624d46f34c9308fa6f6d43777de367ecdf13b686b76a2af33ab`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:12:20 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:12:20 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:12:20 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:12:20 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:12:20 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:12:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7c87f0250412d39db983fbd28eec569f37435ce046bab9e8eba512b425d0cd`  
		Last Modified: Sat, 12 Dec 2026 00:12:41 GMT  
		Size: 104.3 MB (104295198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9203d708fe6718b2f8caec0c230e280c23a15a79e4b95bc3be7ba4cb0c05130e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5213659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e933b01616daf1aaf27a0bb92bda400871a484c1b41cdc6783e1259023a82915`

```dockerfile
```

-	Layers:
	-	`sha256:1f228f988e87fa24c924d9cdf05e49668a7ce38841aaf94277536de88f85d823`  
		Last Modified: Sat, 12 Dec 2026 00:12:38 GMT  
		Size: 5.2 MB (5204312 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16e307fcb1fde9e5869ab9c62dceafb2f1c182e3b8598698d41945c10af0f077`  
		Last Modified: Sat, 12 Dec 2026 00:12:38 GMT  
		Size: 9.3 KB (9347 bytes)  
		MIME: application/vnd.in-toto+json
