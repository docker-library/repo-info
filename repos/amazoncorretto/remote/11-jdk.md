## `amazoncorretto:11-jdk`

```console
$ docker pull amazoncorretto@sha256:4854639eeb2553d0750ccd7d61a069977e3e4af81d37500f3c1ca9b322b90545
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:e66a498efeab4a761dcb6c21f10bd47a112146f13ae339bf6156c475734bf350
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.2 MB (208163445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f97bc963857147c256a2fa876fc573d5988963957277820400152abadc1ade1f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:04 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:04 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:04 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:04 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5a37393d7fcbfd5f5f7eddf37bd2c49658be154f6eca0e350a479e482db056f`  
		Last Modified: Sat, 12 Dec 2026 00:09:23 GMT  
		Size: 153.5 MB (153539554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5d2b4620358f1da2cd296ff3fac3b447e73be92f01124137c9b03bad23bacac0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5364764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e18549f2e934235668a4125220be27a91246020f362a1842f07b21c632570352`

```dockerfile
```

-	Layers:
	-	`sha256:14267010af5b43cf04e6207de34078e054450eb1036c4b09e0ab42f6a7c6770e`  
		Last Modified: Sat, 12 Dec 2026 00:09:20 GMT  
		Size: 5.4 MB (5354278 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef46d70ca40445778cee267a009b377c342ba98ac26e8970443db6766ae1bdd2`  
		Last Modified: Sat, 12 Dec 2026 00:09:20 GMT  
		Size: 10.5 KB (10486 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:996a948401ee3afd74480acf1b6fc8f5620f2b92b66c8da44e212c519e1aab1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.6 MB (205621688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45ad0ba8e6f77826cd45dd7271b83b641788ce21659dd5b9f38ee2bd80b28be8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:57 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:57 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:57 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:57 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166b09f23d7ece4edfffe0d42d66bc2199b732caf609994b2542a562baedb88e`  
		Last Modified: Sat, 12 Dec 2026 00:10:19 GMT  
		Size: 152.1 MB (152133894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7ed8a00b1367d5130cb57cdee8cd8a9d1e3542dc5c165c4f469a1e5a57391659
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5364702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b825de0fccd9082aaeda233978dbab9b5ace7d3369144f3b7bb24ae5b5dfde47`

```dockerfile
```

-	Layers:
	-	`sha256:0365233ff86d07d8188952d0ae3f8b2f9b028a2f2a23198d8b841e4cfd57bd08`  
		Last Modified: Sat, 12 Dec 2026 00:10:16 GMT  
		Size: 5.4 MB (5354088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a258e8476eee0c7983d142f985c417da424acaca7fbc987ab12f6654a89f5c4d`  
		Last Modified: Sat, 12 Dec 2026 00:10:16 GMT  
		Size: 10.6 KB (10614 bytes)  
		MIME: application/vnd.in-toto+json
