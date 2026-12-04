## `amazoncorretto:17-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:9ebc7acc37e4c8f5a163cc152460b366f8a5fa081724969044b3867fd7167c68
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:17038fb34a2fced7ea194b62ff2247c1e42c6387516fae47823046f0d7b85ee1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.9 MB (137913484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a99e502b8d6d21b7f4aa18fbe8a837e5a1eaa510e23a38d2f187be3f6e4de8ba`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:22 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:22 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:22 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:22 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:22 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3bc52832d786785a7ab82b9682591f96383eb41e14faa9150fd20ae8f66368a`  
		Last Modified: Fri, 04 Dec 2026 03:10:39 GMT  
		Size: 83.3 MB (83347650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d20ebc4e4536d4993c1d8c001d8386288d72011bdacc95a14c6beceac22d9571
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5231987 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d5574684570a2a3966c3b3f16eec80b6628916f7514e78cac5ab55481346da4`

```dockerfile
```

-	Layers:
	-	`sha256:58e341ca0cee790a5af7a7af4b9386e356e102f5609121b010654904e5b5fd49`  
		Last Modified: Fri, 04 Dec 2026 03:10:36 GMT  
		Size: 5.2 MB (5222557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aa586435e5fe44cd2ae2e33016c0aab224757bba765927aee7d08bc99bf2e39a`  
		Last Modified: Fri, 04 Dec 2026 03:10:36 GMT  
		Size: 9.4 KB (9430 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:2ae202ed4632309f9aafa0b6c3b831dcb23d821075f1a080e934147100487c78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.2 MB (136241010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79b7f85a7f26b2f55a152435a827807625967bb46e5db91e5538728ea1f7bf40`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:36 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:36 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:36 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:36 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:36 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ced437d06961396cf13f3bf9069b6c93452f4c163143cbbc785683d3ea8938b`  
		Last Modified: Fri, 04 Dec 2026 03:10:55 GMT  
		Size: 82.8 MB (82791641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:af2b94765c7013edeb40ed914b26f6e94ba6fc8d1dd60a3fc65c259238560a25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5230884 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95ddb6266fa7ca5b53c373c6e4711d38cc0238b0010fcb241b20d779a1bc08b0`

```dockerfile
```

-	Layers:
	-	`sha256:3287e202261b0198886247152fd075070b18990cf6babc308079774b12ff1739`  
		Last Modified: Fri, 04 Dec 2026 03:10:53 GMT  
		Size: 5.2 MB (5221361 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0743e82b5b60fff920ce154bbaa55c4a5e2ecfd49ee3e7074c92df0e93094e5c`  
		Last Modified: Fri, 04 Dec 2026 03:10:53 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
