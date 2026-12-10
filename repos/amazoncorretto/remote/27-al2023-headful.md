## `amazoncorretto:27-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:5becef23e34986d2b03c9c4476f27a069a0fbf7580a1ac4c748d97580aee7f5e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:82bd30ea2b2fbe6bf0ce8349f4570b47c5924258f39a91355a61b2f189329508
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.6 MB (160587173 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93018ac72669765474de84658f296acde1e60976f73455bafbc3bd863fcc982c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:37 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:37 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:37 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:37 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:37 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ef7faa8f858a78eddc5f02275e9b3def0cd5beda03e6ace24d07bcdbe1d6d55`  
		Last Modified: Wed, 09 Dec 2026 22:12:57 GMT  
		Size: 106.0 MB (105963629 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:fdef4267d4106f1d03d3bac34002bff4df4a3979b17852927cd1a84c398adc34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5240355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de22b14658a6c7ff6ec963644bc2d9495fc3433b1256beef3551d0bcb99ab962`

```dockerfile
```

-	Layers:
	-	`sha256:a6373731fadc8f4f651e707f348b28a5a1f5f37d69aaf6d0b2e0549c04bda453`  
		Last Modified: Wed, 09 Dec 2026 22:12:54 GMT  
		Size: 5.2 MB (5230931 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:35ce9a59746727e9c425ad82b951f7a36d6fe045a9d9c912f33f29dec49b54b9`  
		Last Modified: Wed, 09 Dec 2026 22:12:54 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:dda077a279b4575c6d80177cf297fd18911a53b780b6800705b72efed253f67d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158521786 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17565474a73b283f96d9ef61a468ad181c84a8bd7a1187541e15d06c1cd3b3ae`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:34 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:34 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:34 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:34 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:34 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a9b10df73e20a816b22763860aebbfc680dac0f87490e2825545504fdf2d05a`  
		Last Modified: Wed, 09 Dec 2026 22:12:55 GMT  
		Size: 105.0 MB (105035499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2d2490734df148bfb93611ab54382cf28b4bc32ad59776deaf55a8120a305703
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5239258 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c07fda81d2117afde2171b7149248462f74dc490a070412dbcbbaeb1777b50d`

```dockerfile
```

-	Layers:
	-	`sha256:2d80a1727d91fa0375f8e9cdfa819a84fe9dd916a63e85cef7660f7a8dd8e843`  
		Last Modified: Wed, 09 Dec 2026 22:12:52 GMT  
		Size: 5.2 MB (5229742 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a0c4b77050245c8d4fdbf54282268f5fc7cd3588dd6d4d1a5b38ef59bacc62f`  
		Last Modified: Wed, 09 Dec 2026 22:12:52 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
