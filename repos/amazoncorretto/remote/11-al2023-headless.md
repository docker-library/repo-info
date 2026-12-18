## `amazoncorretto:11-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:0345b82aa01a73517afa783ffbfffb3eb855a3088abb82d3f8a8d77d7889a180
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:d0404bdbdbd9ab2cb3226f53e36ebbf476572d9a3d1ebb24f15f5da33e587cbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.7 MB (130741102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b22ab65c2d885f02d9727ae9ad07b421487bdfa24ffb3b29c057ef82ec8ef7d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:17 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:17 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:17 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:17 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b830c7c6c77c0119f8d88fbd185e9a08b50e6c8d4bbcdf217d9668fdff076b65`  
		Last Modified: Thu, 17 Dec 2026 22:10:58 GMT  
		Size: 76.1 MB (76092918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9acde90dbcdd7d096c00853761b4b752bfdc5c549cbb6687972bc86e922140f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5263533 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7902285a09dcae18d39e2a31a84cca856f1ee19fda73485a0937521ae26cf950`

```dockerfile
```

-	Layers:
	-	`sha256:4eead7dbce532365715529a9ef8a8bc86dd79bcec935a9c860639a45f3adaae8`  
		Last Modified: Thu, 17 Dec 2026 22:10:56 GMT  
		Size: 5.3 MB (5254370 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b3b4cfcee3830b1a7b5c629c024c8b3c2391f98e7f4493c95c2e97d0e328b78`  
		Last Modified: Thu, 17 Dec 2026 22:10:56 GMT  
		Size: 9.2 KB (9163 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:cd7d26ad2acf8ff86483adcaa999d1660935579e87bbab048891f0bf86487ef3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.9 MB (128856970 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ebd1b5d07a53ccb56b3ba1e13ac6390598ab95e97d6f510838fe19858457029`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:24 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:24 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:24 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:24 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a9e92c2718b65239972ea8069a7679b1b4b9344caa675d532dc383eb4964658`  
		Last Modified: Thu, 17 Dec 2026 22:11:10 GMT  
		Size: 75.3 MB (75345797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e604616758d82b36b60b1a3e7982896ad6c508a790c44e561efe7e058e0e153f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5263255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9f2e36b49b2406df8f3226821bd7e2b59b98009eba6bfc1b40cf82417bb36dd`

```dockerfile
```

-	Layers:
	-	`sha256:3935a95dbd517a8a605743651c1dd4552281c4f9e1b5ad5ff85741a8b2e99fb9`  
		Last Modified: Thu, 17 Dec 2026 22:11:08 GMT  
		Size: 5.3 MB (5254000 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:356e9578537685f71aded79d73324445063a23b1b8036ca2afbbead9fadbd51f`  
		Last Modified: Thu, 17 Dec 2026 22:11:08 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json
