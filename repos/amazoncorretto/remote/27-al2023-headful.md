## `amazoncorretto:27-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:1a1c6dd76d0d35ded8649e5ff03cc9228cfcd1c558dd272362db9ecb42353ad7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:bca4996c4329bc8a9428ba2740912e99681d7b117d9047450b47704b3e9c9be5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.6 MB (160612459 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65fea53658fe07d15c4c5772c19ee0676f97ec98d9ca9796f48852d6ea85be2d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:57 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:13:57 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:13:57 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:57 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:57 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:826ac3ee636eb0c509b871d350304f9073c9b579fbeb641b877badb3ca3d917e`  
		Last Modified: Thu, 17 Dec 2026 22:14:40 GMT  
		Size: 106.0 MB (105964275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9af40249096202f3edeeda6c9cf8d87817c46ac91e201256c29f507d5220fbb0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5286153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:778e021c96c0b7cd47bc01c10efb5fe4dc1804f162482e7c4ed81a90f1cd86e9`

```dockerfile
```

-	Layers:
	-	`sha256:778883b626273fef3717bf5592a916d2dd87015f2fa62799a5e5ab1bf02d92fb`  
		Last Modified: Thu, 17 Dec 2026 22:14:38 GMT  
		Size: 5.3 MB (5276729 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dfd3f372092d59a6f787b1650171387391973ffa146c52985e27f454114ac7fb`  
		Last Modified: Thu, 17 Dec 2026 22:14:37 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:afdfd1c1688ba3523318239208c32e456cf1c6f9b13b6f88356cb99425f90f02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158545862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71ba6d9aead2d8a9168b973b56dd65e0b29085bf4fc1fc187df2e18bd376b08c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:08 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:14:08 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:14:08 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:14:08 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:14:08 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:14:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcf06492757a7997eac2d942a73994cfdd40d03fbdd505e887b3ff85570ae994`  
		Last Modified: Thu, 17 Dec 2026 22:14:53 GMT  
		Size: 105.0 MB (105034689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c2b8819e4c7b97bbf0cd0b51c388f39cc7f29bf05ab7c72f902d603a2573a0ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5285056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:232e8f52dc5fbe07f920d01c3271641ff470f4f460ac50d2a128192f74fa4b6e`

```dockerfile
```

-	Layers:
	-	`sha256:9a4a263757a7481ec4a9085482a5764a1d10c6e8eba8d76bbd23dfe031de1a18`  
		Last Modified: Thu, 17 Dec 2026 22:14:51 GMT  
		Size: 5.3 MB (5275540 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fd8da125d85e6d8babf1210955c0b98bdd4480437c150ad33f3150ec534d717`  
		Last Modified: Thu, 17 Dec 2026 22:14:50 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
