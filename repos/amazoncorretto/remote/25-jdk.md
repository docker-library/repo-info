## `amazoncorretto:25-jdk`

```console
$ docker pull amazoncorretto@sha256:870b943f89ef9a7daf2282a01bd1b65dd3c04eb911bcd284f1efbe06f1c3c0ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:f0d0f802565d551537785ac07ffb02a6a3949bb31a25cc9bcd85bab366146618
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.2 MB (244213738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13aee8475a87a0ff20ad939c28a373817eaf39b1470874a186d44dfc8045e0dd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:48 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 01:11:48 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 01:11:48 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:48 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:48 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a55c44970102374d817054fe0825b519ad0938c9009f66b85f45ef65006d1bdd`  
		Last Modified: Fri, 04 Dec 2026 01:12:10 GMT  
		Size: 189.6 MB (189647904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:22b2d7dab43946c8a040e29feaae186fc6a8f1787a18d052098d6576c5d7f6b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5354190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16a705c1ef2e80f4207cf5417a5a9e94fbffea5f49d3915007207adc14114ddc`

```dockerfile
```

-	Layers:
	-	`sha256:288a2a15dc592412276bc53f5d2b275fb29711516c9d93f8f17674b83a372600`  
		Last Modified: Fri, 04 Dec 2026 01:12:07 GMT  
		Size: 5.3 MB (5343484 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:75b6dd96edf008404afc005c8eef6379cb9a7897b3ac1592104ac9acc3325211`  
		Last Modified: Fri, 04 Dec 2026 01:12:06 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:80aea7f24ffc0a95b1287a3949cef0c431924ef40cde89b2b8ea6c11e74d6ed4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 MB (240984607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eac2e625415cdd0f66e888ecac872daae987a10bac7a0b73dd334429fc7d6c3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:49 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 01:11:49 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 01:11:49 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:49 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:49 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c21edf75ad7295a807f5b21d8a4a0295bfd3921d748c6d202b7b718dcfa126bf`  
		Last Modified: Fri, 04 Dec 2026 01:12:14 GMT  
		Size: 187.5 MB (187535238 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3b9a39236eccb9d001de9723b9b14f50a7fcd5a5fbc32cdebe786bfb0da11d19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5353299 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46efa0b40df2f3c776e171c6d45ecb9eb3bede3ba883dcfe66acb2d4953a0e8d`

```dockerfile
```

-	Layers:
	-	`sha256:605da5790e414d9ca84dd7ddd615526e3b8d60f112648bef911b89f94d004f77`  
		Last Modified: Fri, 04 Dec 2026 01:12:11 GMT  
		Size: 5.3 MB (5342465 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:366eefece5e275c89b8dbbf71c5e0c4f0c5df668a07b8bebef4c659a7c7edb40`  
		Last Modified: Fri, 04 Dec 2026 01:12:10 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
