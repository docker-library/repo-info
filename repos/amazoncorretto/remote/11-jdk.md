## `amazoncorretto:11-jdk`

```console
$ docker pull amazoncorretto@sha256:e30ce73ad4b662650df75f7d78316267f51f03bcbb5da7e7eefccc7363403744
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:445418cf9e91ad09e2dee90d8cea4b0c8dfc5d932bb935004a9ac1900e9a5ea0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.1 MB (208108852 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6d9a18df781c64d5776a3faa6845a44593b1a2ad3e8b94f6ffe641058c5ce5b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:43 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:09:43 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:09:43 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:09:43 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:791573fd397c2b0ff114a5cfa18a27b97d83fcc45bed7ada33e8cf8324b5a294`  
		Last Modified: Fri, 04 Dec 2026 01:10:04 GMT  
		Size: 153.5 MB (153543018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:174c7aeb64e05cec7c4a9eae348ca375255235e73ea884aa7ad9769a70affb88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5364678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d97c8c2926a213a51c52f6bb284508d01a6dedf698852c9c017b293b625b3ffe`

```dockerfile
```

-	Layers:
	-	`sha256:c2bf85334186e2e397b9acb29cf6acc5d136194a351b0426b4a60cb4ad03bf6a`  
		Last Modified: Fri, 04 Dec 2026 01:10:01 GMT  
		Size: 5.4 MB (5354192 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b9e98e07ea6709b82ebb92565686e361d5dfa6b59dd670d912e1b9eaf93bbc7`  
		Last Modified: Fri, 04 Dec 2026 01:10:00 GMT  
		Size: 10.5 KB (10486 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:16f19b4b064a24baa1587830a49041d98481879e5a0f0fec8068a2d78c2e2939
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.6 MB (205581644 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee73341be0ba2214027366e25d76a360208f03359726ae438285f827639c6a50`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:02 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:10:02 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:10:02 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:02 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0709fff815ee85d63f433a75efcd9a7b812d4b273a51f2b561b86c2fe29c46e`  
		Last Modified: Fri, 04 Dec 2026 01:10:24 GMT  
		Size: 152.1 MB (152132275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:21ad12e6413aafa95dabeed6cd234695f5d9f5aafba6635284a82c0b7acfe1f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5364615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c805a737bb14d9fdce583fa1461cda035c75e8c7fdafefc8420417f1f9c35c0`

```dockerfile
```

-	Layers:
	-	`sha256:d485872ebfe709d903932cf36162c620b0263ffae390b315a8e18b01d421833e`  
		Last Modified: Fri, 04 Dec 2026 01:10:21 GMT  
		Size: 5.4 MB (5354002 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4dbad61cb12e3b2503517a6d9b40350684a6ce81fff6b370354b0212f11c6758`  
		Last Modified: Fri, 04 Dec 2026 01:10:20 GMT  
		Size: 10.6 KB (10613 bytes)  
		MIME: application/vnd.in-toto+json
