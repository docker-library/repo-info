## `amazoncorretto:11-jdk`

```console
$ docker pull amazoncorretto@sha256:6f2e963ffcbfd65f77b4f917be9dc56efb3cd02ed937284371bf01920b47762d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:b709d7fb7c0b0c55b5b102f4cc2a75530d9cd04ab5c9e113116c31f6fe7aa5a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.2 MB (208163408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e911c86c75f80a915f62453677888f2172e1d1b31b9bfeea8305b775981d5601`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:19:20 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:19:20 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:19:20 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:19:20 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:19:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25f1a0f1127440feea8ecc1b634bb1147e004574211130a05b90345cf08bf382`  
		Last Modified: Wed, 16 Dec 2026 03:20:06 GMT  
		Size: 153.5 MB (153539517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d87b42f7f3fbb25ddeebacae8499c79a3e6b0ab8720866628473b9f16600b4db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f561493ee948bb4f85d41d48f51f4fbf9e747b83ee037785bd87bad32161deea`

```dockerfile
```

-	Layers:
	-	`sha256:f17d7bff41164d6874727c310d076d5706ff31b70ad014a751e7663aebe44c2b`  
		Last Modified: Wed, 16 Dec 2026 03:20:03 GMT  
		Size: 5.4 MB (5401936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:34805c9008c498cc14aad9337e9354032f1868d4d7182fe3f62299d60b1e4e32`  
		Last Modified: Wed, 16 Dec 2026 03:20:02 GMT  
		Size: 10.5 KB (10486 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3d7b51e44511903b70600e896e5ce49970f2a145cde4101f292182ae3d8f133f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.6 MB (205621757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2207a6ebd5bb57a69a457623dfd9236a294c6e9b5d01dffc56f0efc3300530f2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:12 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:50:12 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:50:12 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:50:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b044a4ccb3d5451d3334acaa30d7902319a95fd82c64285e8cf7908f37d8da`  
		Last Modified: Wed, 16 Dec 2026 03:51:13 GMT  
		Size: 152.1 MB (152133963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:77506f2f498f07da3cba2e67db150b6668a7871ac45befce1f5a58c50af0b017
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d374ffff1c1b3f446af837de55ce1f8bb316f6f432937565c125a39dc957777`

```dockerfile
```

-	Layers:
	-	`sha256:5b6d1b65eba687f864f7a4b75925611394ed31fcf9a6313a02136d16f14fe8d6`  
		Last Modified: Wed, 16 Dec 2026 03:51:10 GMT  
		Size: 5.4 MB (5401746 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3aa88ae471922306db5ab3a3d53732e4c2dd82ab1d80a93cbb3df2830bb2ba4`  
		Last Modified: Wed, 16 Dec 2026 03:51:10 GMT  
		Size: 10.6 KB (10613 bytes)  
		MIME: application/vnd.in-toto+json
