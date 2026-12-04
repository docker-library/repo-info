## `amazoncorretto:17-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:e208a2bde6d7272a0da325f564fa3d02c58342b636e9f92fa8eea1a7fd21de4a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:9e93b1256f4bfb659016480977325254081263ca037294e7572d7e5561c85cde
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.9 MB (137913520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d0b86260698f2ed4bed871a49e9bf4f80c9af56b752bc518b5e24f0e69ca963`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:57 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:09:57 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:09:57 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:09:57 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:09:57 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2719ea57770ecb5489fb7952a127ee0988d8f9d7015a47bea1531f8e8b4bd50a`  
		Last Modified: Fri, 04 Dec 2026 01:10:16 GMT  
		Size: 83.3 MB (83347686 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:cb8c8f3edd7e8d961a52ee1806d79c1a3b074ac12bed52d4516a44093f04986a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5231988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83be3f674c33d6a868c850994e06c9fe082ee2ec136578500aab714b9dcaaac9`

```dockerfile
```

-	Layers:
	-	`sha256:7434a92a46bcc8c8a6d4f2a0460ef68b2f3db92a27f9980debfe138f3e960853`  
		Last Modified: Fri, 04 Dec 2026 01:10:14 GMT  
		Size: 5.2 MB (5222557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c002dd4564013fb144d70beb4fc30302c0d8e1975bcc7a59d573765ae3d181f`  
		Last Modified: Fri, 04 Dec 2026 01:10:14 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:198c1f03a0753e32bccb536df0e4f8ed2c397b8bd3d6049904104146944de00a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.2 MB (136241065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:370b27dbf86d338d59416e72fbc63b81f69e21b9a7e244cb25dc21f061f2dffc`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:39 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:39 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:39 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:10:39 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:39 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10b6b4cc6284af30e5af1c9e012428c2bb16372463873f39fbe0a289f4aa72cd`  
		Last Modified: Fri, 04 Dec 2026 01:10:57 GMT  
		Size: 82.8 MB (82791696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:30d31e2596d6d81a3d1e3794128c60a8055ddba22c33b5b41ba3269da0f51690
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5230884 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca238077b158458ff73331c068d2e1c4b2f230c45c0b9e7a679768857eb156d1`

```dockerfile
```

-	Layers:
	-	`sha256:a0bb718493c526c603928a64be2729344696534ec96f2208f0fac6acfac6d901`  
		Last Modified: Fri, 04 Dec 2026 01:10:55 GMT  
		Size: 5.2 MB (5221361 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:99621bee7058c8815306164c228598c66b783ef739dc501054281048a93971c1`  
		Last Modified: Fri, 04 Dec 2026 01:10:55 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
