## `amazoncorretto:8-jre`

```console
$ docker pull amazoncorretto@sha256:17252e66f1d4374c9e74cc4040d51f572624a55850252db0783fe9d55c8dc5fa
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:f8ce8d99c6e889959ee7bbb510bd2336d87cc723132e54724ee778e37b2b44de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.4 MB (109363359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a05628d52acec6afb6307c9856e81659db6f1caba591a0eecf6a8fa6b13cc6c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:08:34 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:08:34 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:08:34 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:08:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8903a5a3ac3d70540033b0753bcde29e08dd57b054e099218b0905765007b4f1`  
		Last Modified: Sat, 12 Dec 2026 00:08:48 GMT  
		Size: 54.7 MB (54739468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e272cc07e3a04e51dd08563cbe3fa25f1575ab660f0652275b557be91148a713
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5228150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e7b3ba009317e9b071125e8ee0d5b418e4a96c20ac1062e22ccb0bc1ff6a321`

```dockerfile
```

-	Layers:
	-	`sha256:fd7d7bb721bcdc3cc280da4e29b136b524020e79dd2922c984d1cc529f8afcb3`  
		Last Modified: Sat, 12 Dec 2026 00:08:47 GMT  
		Size: 5.2 MB (5218363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4182dd3209d617c4ef2d38db75e4a757687be8b1b21c6d135fa995219ff7b38f`  
		Last Modified: Sat, 12 Dec 2026 00:08:46 GMT  
		Size: 9.8 KB (9787 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f7b1d03879e3968cc1c069b1b3fca88db5f6d517be94fff6322b3053e104f62e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.0 MB (107966330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:889e8e1dd432d974cc9aed76bed9d15b92fbd1244b71f52664a469db47ddd2f5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:35 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:09:35 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:35 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b03f4e343798e940a3c313b934717ff293bafe594ecddf0a58d801c36959e3ef`  
		Last Modified: Sat, 12 Dec 2026 00:09:50 GMT  
		Size: 54.5 MB (54478536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f57eedd2edc7beefaf61cd6fca485666135bde65ff74346bbdd331f839c9011e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5227935 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6c3f7b610a736383e34a6cc5c32dc4960baa3ec77815d722e4653d786b87631`

```dockerfile
```

-	Layers:
	-	`sha256:088b35f46a98b01c61fe7ef9af92af0ea1c6a9871c9ea85d0800cd4f6d50c93c`  
		Last Modified: Sat, 12 Dec 2026 00:09:49 GMT  
		Size: 5.2 MB (5218056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c2229af971e355c66f1fc74190ca1d1f49843040204d434a70db89d357a28a1`  
		Last Modified: Sat, 12 Dec 2026 00:09:48 GMT  
		Size: 9.9 KB (9879 bytes)  
		MIME: application/vnd.in-toto+json
