## `amazoncorretto:latest`

```console
$ docker pull amazoncorretto@sha256:e7e1b99bb105b9872b9ff957ab555c3fa78f6129b69e74b472687d48169bb600
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:latest` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:94601b1b3c7ffa239d712fd8f8a3bae879864ded9b900b2da7a87f5f63460a18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.8 MB (172750188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71e807256863f9a4979154d73c7d3a31105233e434d9eb317f146937b71e5826`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:18:12 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:18:12 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:18:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:18:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dffb6eab08fd006a7fd7f1e91a62b03d38245b3f82f62827617a43fdee2a3e2`  
		Last Modified: Wed, 16 Dec 2026 03:18:56 GMT  
		Size: 118.1 MB (118126297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:221d3b5c33b8a617b93112cd91db3949932ed2b84f3bef684dd50507e455fb94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5782236 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79203e77ee6cc8e037e11ab6ecde99830dedb224f97a457d5eeff9d17c13d96d`

```dockerfile
```

-	Layers:
	-	`sha256:25fee5227e3bc913abafefd639810692c30570271fbc7ab56cfbb5efbd842a12`  
		Last Modified: Wed, 16 Dec 2026 03:18:54 GMT  
		Size: 5.8 MB (5771336 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8450d4136972c8abb760b6f3d53818f66db9b6c72726773da310b6ff7ccbcb90`  
		Last Modified: Wed, 16 Dec 2026 03:18:53 GMT  
		Size: 10.9 KB (10900 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:latest` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:07b93a5aff8853aa064010a7f5450e10c7d826ef772dc57749a2ead849d13414
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.5 MB (171500625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5906180dc6be660da4455853cca23b6d6aa9785b1bb1a75d98e5519c22983bb8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:49:22 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:49:22 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:49:22 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:49:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90e15f3e8acc495a380fc8592497771e7204c0b3b8a231f28b542fabae69714f`  
		Last Modified: Wed, 16 Dec 2026 03:50:08 GMT  
		Size: 118.0 MB (118012831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:da5cdcc45bb0606f9b02111be1302d9ba763006032d0d6f517e3b93129fe2490
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5782679 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce8a25df86a810d8f68312cd3e6d826afe9694f7476427e6a51f98bcf32d7c49`

```dockerfile
```

-	Layers:
	-	`sha256:ce18a427cfc19161993c7f123b5124483385a392f5d64c8ce93c2478e21c7a7b`  
		Last Modified: Wed, 16 Dec 2026 03:50:06 GMT  
		Size: 5.8 MB (5771638 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c9601b5d8d6232e25f913a813bee9ed9b182bdf9a10b41f57324ffdbb40f5c06`  
		Last Modified: Wed, 16 Dec 2026 03:50:05 GMT  
		Size: 11.0 KB (11041 bytes)  
		MIME: application/vnd.in-toto+json
