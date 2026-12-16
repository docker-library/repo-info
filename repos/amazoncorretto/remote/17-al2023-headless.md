## `amazoncorretto:17-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:8ad335d06ad84d60e4bddbafdda5f7e2d013204d92ffd5cc3bb7cbd31fec5009
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:a68388e8b45cc9cb6631ed0fca37ce41ba194cf6aa831bc73f8c49d297e2aaa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.2 MB (137225229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a79e34b3e79b6339bff08117834ecd18add14a7563244de135928983727378b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:38 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:20:38 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:20:38 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:20:38 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:20:38 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4b47cb87b6218e472eba7c56c57c0f4ca05f7818c9176720861d6dc86a3f530`  
		Last Modified: Wed, 16 Dec 2026 03:21:24 GMT  
		Size: 82.6 MB (82601338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6f86cc0675957793c3e34bec6f1e49aec8fe184df0a3c98239603e6c411cd7c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5250522 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f6c4192b1b24867e395ebbe7d21b9f12e53c3d5bcba7bcffd4894312c1b4cdc`

```dockerfile
```

-	Layers:
	-	`sha256:9d5d6f752d8b15284985237c1318d796e9c67c74ca360e34c2971b9719f90208`  
		Last Modified: Wed, 16 Dec 2026 03:21:22 GMT  
		Size: 5.2 MB (5241260 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bf1905d7a94e7ffaf5cf323f22be59e8e254b5602913b3bae2358c1e15259969`  
		Last Modified: Wed, 16 Dec 2026 03:21:22 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:6842a0ad74c26a9ee833a9caf4782ad0e9ab8e7cb55d40090e0e506980b315e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.5 MB (135537854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:578aecb4a5a2d09abbf80a7f28cae40d59301c8b2ef3f3cbc8c0981dfe724255`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:51:46 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:51:46 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:51:46 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:51:46 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:51:46 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:51:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb03c2ff28f7749356b12be1f23f2ae249e1910db387688e03eca4bae578f1d1`  
		Last Modified: Wed, 16 Dec 2026 03:52:30 GMT  
		Size: 82.1 MB (82050060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:915570bdfb0c21434ae8a57f3f5c0e24dc29ab04f5dafabb5d306f3ee8fc06cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5249415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5aee21fe6cf799331619912fec00c017d8f00f4936fbda26331ca2af127c27d6`

```dockerfile
```

-	Layers:
	-	`sha256:069dd8809f610f07631b685f7bbcd00fca9732aa2383a6f1decb905e80385e95`  
		Last Modified: Wed, 16 Dec 2026 03:52:28 GMT  
		Size: 5.2 MB (5240061 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48b3357d1c10aaa526a6abae7713ca1cd4434ba760504a30657742a529476e8a`  
		Last Modified: Wed, 16 Dec 2026 03:52:28 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
