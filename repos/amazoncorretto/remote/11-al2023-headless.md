## `amazoncorretto:11-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:77e18ec9860a95f8318e1ac12a5a1dd1134d2cd283c6c5ea77c4571d5e57724f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:1201b316bb73001e3d76b192348316e9909da86a6d92a1359b85122d3dfcc7f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.7 MB (130656758 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c386eb25859b903953f90a9caefd413e07b8f3958f3921eb531709ed2b6dd79`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:20 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:10:20 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:10:20 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:20 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062237d66ac26d4d10c8c448b9be50fb64224b9e37c54fcd0c9cf098527f24f`  
		Last Modified: Fri, 04 Dec 2026 01:10:36 GMT  
		Size: 76.1 MB (76090924 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:700e27a7c75b102377b4bf032dff6dd1d07b9123b0c332ad269938267356bb5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5219399 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d216819be9e1079cb34123badee4f332c5a3f0eced2c4cf03f7eea1456e062b9`

```dockerfile
```

-	Layers:
	-	`sha256:bb468a452f9beb838956cc1e3345769520f2f209217dcdace1875392b28cfe22`  
		Last Modified: Fri, 04 Dec 2026 01:10:34 GMT  
		Size: 5.2 MB (5210236 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:945bab2b9f1d687c756c5ada11861d185f8393f46bbed441544a57c339ec1dde`  
		Last Modified: Fri, 04 Dec 2026 01:10:34 GMT  
		Size: 9.2 KB (9163 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3dcfbcab5b08bb05eae32c008e1e8593e8e01016d118da20192ac71df4a2fcb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.8 MB (128795712 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63e61489355a1f464da06d62195e288a28ac8e415dd882a06859ba9ecc3174da`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:33 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:09:33 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:09:33 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:09:33 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b71380eca9c9370abc42129942f40b0d60c54b9cc129a423e64d9de0f1ecdd1`  
		Last Modified: Fri, 04 Dec 2026 01:09:50 GMT  
		Size: 75.3 MB (75346343 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:90e3895eb460c57df71cbc5a6761a6a2e1c0fd5d2944ce5b5f025fc0fae4f71b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5219121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:432f8e9defd5873cc8823f6aa8c7f0651de641946f463bb3d2d5b5d1f80a7381`

```dockerfile
```

-	Layers:
	-	`sha256:073bbb449a27f8ba3be30454c87bc5c718372d2a6f9cf07e865e8beecbfca5fd`  
		Last Modified: Fri, 04 Dec 2026 01:09:48 GMT  
		Size: 5.2 MB (5209866 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4ea3663443fec5343f1ffa57d73ea5f0e6139c7e62b7e80fa5e4e939ba47cae4`  
		Last Modified: Fri, 04 Dec 2026 01:09:48 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json
