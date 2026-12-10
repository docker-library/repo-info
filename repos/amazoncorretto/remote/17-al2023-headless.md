## `amazoncorretto:17-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:8342466ed2da917880a66b9c75089f30c7c0692c37114b62179b1f197c26b1f4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:4435680bc0d4f36f28b6c68ad22c27fe32315df8b73befd3c30224cf56692a99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.2 MB (137226013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bde9a6110c89e008e515ccfed0158d0aa447282ced832d01fd754dec5cfc969`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:59 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:59 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:10:59 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:10:59 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:59 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36bc1e22e6855a102cdfe2609afeb366b0ff37f71c0c9e97f8195eb375b2da45`  
		Last Modified: Wed, 09 Dec 2026 22:11:16 GMT  
		Size: 82.6 MB (82602469 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a9a170fd1208bb645a89051f0528881a7b1546608bccb5d44488421bf2c6545c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5206476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e61d55366466606b659fd37c9f187098d49b28f6a3fc82f8c0bc8da26dbb131`

```dockerfile
```

-	Layers:
	-	`sha256:32c2dcd8cbf1b8096f3c580147a893d8647a003731f921e0e7db6f6b265f9ef5`  
		Last Modified: Wed, 09 Dec 2026 22:11:14 GMT  
		Size: 5.2 MB (5197214 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e308abbd98fa43c2d39fecb909fdeb92fb721a0a8b4f909f58c4b63d10fe973f`  
		Last Modified: Wed, 09 Dec 2026 22:11:13 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b00e0d56aaba7fcb6cdbee56af7d68c8ddf8556822103b0a35c72a5867a2f6e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.5 MB (135537530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0c6b499dd4c646723b75e0f35736718b41f89bad319f937895d2b363b694ea8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:42 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:42 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:10:42 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:10:42 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:42 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:807f8404f0797d117a095eb22702d3ee96f61496480d9edc6b7c7478de424615`  
		Last Modified: Wed, 09 Dec 2026 22:11:00 GMT  
		Size: 82.1 MB (82051243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6c28e72988ae1582c2af94539c222dbca77c7ced74b2233587c6de21ac87665a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5205369 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a75b914326b6c98df848cbbea62d04a703146853c2261c231aa8206941e2274d`

```dockerfile
```

-	Layers:
	-	`sha256:2f082dd134e822ff019fbeadd9b1bf2eceb0157b14563608662a63c3bb6b7abd`  
		Last Modified: Wed, 09 Dec 2026 22:10:58 GMT  
		Size: 5.2 MB (5196015 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d66722c77f0b20637a2df84fc6b637b81892a28c45f7cf238457176d12b11e8`  
		Last Modified: Wed, 09 Dec 2026 22:10:57 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
