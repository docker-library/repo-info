## `amazoncorretto:27-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:4222c83a0d76909a5eb7f90eb63dfb4dea0db578de732e3a8662bdd804b25a2a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:71b2f546c244ae2a593e266f87b47bad787728719a07e7f84e849bbff8a4ba1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.6 MB (149635735 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:465dcfb73d7c51e8600e48bed649d64305aa352cb606f4a19584e2c75281206e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:27 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:27 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:08 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:12:08 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:12:08 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:12:08 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:12:08 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:12:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f3e7be612dd9e02566cf49aced9fe95ad40fa5cbe2116e434bdf065aec16570`  
		Last Modified: Fri, 04 Dec 2026 03:12:25 GMT  
		Size: 104.0 MB (103991388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:833d4aab4ffd4243acb5581870b7637423148dad50b16fb495dade4e4bb8d7c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2963172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a59b6a6664d5e21f40f65cbe90fe1c4b625446e41fa829eb0c3bed195fd6d57`

```dockerfile
```

-	Layers:
	-	`sha256:79839c3730c057183090555274d4c245679c36d99a119d4a4f6c5f3443d44e3d`  
		Last Modified: Fri, 04 Dec 2026 03:12:23 GMT  
		Size: 3.0 MB (2954219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23173ac078d2a8c50a36e67dee4c33fda301ab59bf6dfd06398151a9476c6a66`  
		Last Modified: Fri, 04 Dec 2026 03:12:22 GMT  
		Size: 9.0 KB (8953 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b4956725726ef0d46fb38f34e66bb530e34cb26829c6c8ac792ba04f6eb8a60a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.0 MB (144954755 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c984c66b2b415d6ec101a04ebc4e0127669412c9aaef572f0b99d9ea5301ef8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:35 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:35 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:12 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:12:12 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:12:12 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:12:12 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:12:12 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:12:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98bb71d849b8db1b459d71a215e3d9b536b619e84aa29fcea6833263255912da`  
		Last Modified: Fri, 04 Dec 2026 03:12:30 GMT  
		Size: 102.3 MB (102308548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0502c0de612debda5cfb102eb7900e25321d46ac46720bec3d095bb720345f53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2962583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c90016bd749f4d2be6650f6e760adf40719bd7801ee68166c135244c571d8623`

```dockerfile
```

-	Layers:
	-	`sha256:4c43d181c1ea6545703612bb3863ed3633a0c0184d4a1ff888490cb2cdf27c5a`  
		Last Modified: Fri, 04 Dec 2026 03:12:28 GMT  
		Size: 3.0 MB (2953550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5aac10f59191dc34632fdc7966ae928eb297b77a7c54e9ad4af6ee3e883e44e3`  
		Last Modified: Fri, 04 Dec 2026 03:12:28 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
