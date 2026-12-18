## `amazoncorretto:11-jdk`

```console
$ docker pull amazoncorretto@sha256:a4d0b5f5cc6653dfd1dbdeda42095cd78e085174994abe4cf97f5e628f54107b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:c0e2b6620b9a8e4411aca04ee7b7af1adf5918ce42bc0a44c4aea7de987eef6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.2 MB (208188505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c004b133905c20de15df8cbcc37707035cd29c4a8bd73fb89eba0d1da779c91`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:29 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:29 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:29 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:29 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c709a4d0a8d8f3e71daf26851b0d49cb71e238a946c5601d575c8df79fc3a474`  
		Last Modified: Thu, 17 Dec 2026 22:11:19 GMT  
		Size: 153.5 MB (153540321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2d5d0be9a4f7753f607a89753327228e02e0ada0560d4fb91574c2725981c84c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9fd0bf018b420140710f53007c53b681b1cc3eee698e4fe17f0f3ab7e57b9e9d`

```dockerfile
```

-	Layers:
	-	`sha256:040770500ff8c1dd154dd428fdf92b70967e8d8596feb8f829bc83920e7bd9e4`  
		Last Modified: Thu, 17 Dec 2026 22:11:16 GMT  
		Size: 5.4 MB (5401938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:815360907e59637e63b478dc420f17e30adb17b0236e7972e91048857071a762`  
		Last Modified: Thu, 17 Dec 2026 22:11:16 GMT  
		Size: 10.5 KB (10486 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3c5f594bf7d1c9d3e70d36f2a525578bf2c594b7ddaf13bc0990ece5ab8cdb06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.6 MB (205645497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0ef153154478473057a02853551c2a626b89c0c40db307ea1ed90604b4ac2b8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:20 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:20 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:20 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:20 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d40396548b7454d44b9dfc5e84e2e68823562b3226733d66052e1ecfd489990`  
		Last Modified: Thu, 17 Dec 2026 22:11:09 GMT  
		Size: 152.1 MB (152134324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:dc8c1c2a2abf9946d8e91532a53fcc3efebd6f949aba7da41bdc3547acd14883
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412362 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28007fd4bf303b266f3e4f90d7b1491a690b6ea5b6bb3fed66dfac02db036d5a`

```dockerfile
```

-	Layers:
	-	`sha256:22501a9ea9c8f81cb72a4f998f429d20e83244cc1ce5f2f5e9a85eed6b1cf37d`  
		Last Modified: Thu, 17 Dec 2026 22:11:06 GMT  
		Size: 5.4 MB (5401748 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3626765e0cd150f8efc881fd0a866a881cec3028bd8f910435aafc5d5d28cf97`  
		Last Modified: Thu, 17 Dec 2026 22:11:06 GMT  
		Size: 10.6 KB (10614 bytes)  
		MIME: application/vnd.in-toto+json
