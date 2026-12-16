## `amazoncorretto:11-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:06519b4ee75e60d7da9f55b7e260e122aef4f339bdcd0b5f1c173cdb0ee7aa1d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:610c55203cd4ffe0b362d86b9620edec64e0a1a3643a8fbdbd9231dd85ae541f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.7 MB (130715846 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a323b6ca7563e3b61648bc9dea1eca8e8d9fedd6d29cda56772b5832d6011fd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:19:16 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:19:16 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:19:16 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:19:16 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:19:16 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e7cedc98506e1ba0895697112ae1e177ab003a51041848c0b7a8c0b3f1134b`  
		Last Modified: Wed, 16 Dec 2026 03:19:56 GMT  
		Size: 76.1 MB (76091955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6512c736a005de95c8cb07fcec0aa951703e589564caf8c1fbc1499923e3ce9a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5263530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c64bf17ecefeb39499bf2862f739ee8d65291803ad7e9658208768e6bf34891`

```dockerfile
```

-	Layers:
	-	`sha256:9548163828c34b135c7235a6f68f22f84de829b549d486d343d689525403a989`  
		Last Modified: Wed, 16 Dec 2026 03:19:55 GMT  
		Size: 5.3 MB (5254368 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d8d14eb530d016ef86174a0933aa120cc09656403040660cb36682e61772fa0d`  
		Last Modified: Wed, 16 Dec 2026 03:19:54 GMT  
		Size: 9.2 KB (9162 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:53f596121794184da7698721af84821d7e6a64841a7f6b3ae78d2f3305bc28f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.8 MB (128833640 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58d598cc0333e13cb069dafdb3943cb890280459cab16cdbb2be2c2cf56e5455`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:21 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:50:21 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:50:21 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:50:21 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b93fcf15a6be6132f1b99db70b52aef9f709b7b346487ed6b21f5b74d373143e`  
		Last Modified: Wed, 16 Dec 2026 03:51:08 GMT  
		Size: 75.3 MB (75345846 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ed4a316e7419f32b2ca4497aff17c2ee812ebe1509337802920571b0647f5a82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5263253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a8f3264350325b6f72a65ee2bfff0da4dbf31e77049444c8307ba4d07c9d8f`

```dockerfile
```

-	Layers:
	-	`sha256:c57caae76000ee6f9288df038983842e1d4a82e678055dca5906231ce7e5303a`  
		Last Modified: Wed, 16 Dec 2026 03:51:06 GMT  
		Size: 5.3 MB (5253998 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a7c4afeec291813e7bdebea06492eb8d7afc5900e34a4a307900bb9ceab5ac6`  
		Last Modified: Wed, 16 Dec 2026 03:51:06 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json
