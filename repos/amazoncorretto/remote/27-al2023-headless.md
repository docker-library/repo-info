## `amazoncorretto:27-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:37f6e87798ae472bff5e36e14bd4b609f0f0209c8b0b715ed5c412eccf7d98b1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:8b2c49d8a68e7174e76eb1499f73a288407d3a7bb2da9fac4247221497b299e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.8 MB (159805346 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d893297d98b5fc3e41499c534a63244ca0a1c16b221d1a6ba03d18dac36bc61c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:29 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 01:12:29 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 01:12:29 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:29 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:29 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5e2520a419c25d83e03a2975fb10456c8394a835450e23fe429cd5307b1e689`  
		Last Modified: Fri, 04 Dec 2026 01:12:49 GMT  
		Size: 105.2 MB (105239512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:048983f74bf3b96a62a3897b254deb61391bc47b2fbac5ba7dde69a75f99ea14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5214673 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b09d5a96eb0ba749f4502b081065f0e0222c47cc4bf58f6daed17b945e5d35b`

```dockerfile
```

-	Layers:
	-	`sha256:4a84e8a9562837cba4438dd809eea6c9cdd12339e42c8390145ee3be89c2dfa8`  
		Last Modified: Fri, 04 Dec 2026 01:12:47 GMT  
		Size: 5.2 MB (5205418 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:24f7b1203194d80dcd65c3c31756158d58f76f0e6f2f7af48ac38d08160afa64`  
		Last Modified: Fri, 04 Dec 2026 01:12:46 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:16a2dee697484bafcbee4ddc72302b269ff9c054f73f1045a4551ada95f5c914
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.7 MB (157744596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1c3ce5d25704deffef933ec2065f7909e3020c78c6b431123392371d9c02298`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:15 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 01:12:15 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 01:12:15 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:15 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:15 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a37d4bbacd68c619a864ef598c783e02ed6ac8a343c9fc1434a2d6ce7b334b4`  
		Last Modified: Fri, 04 Dec 2026 01:12:36 GMT  
		Size: 104.3 MB (104295227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1d163a54d85e025108d7fb0e7216beee32dfe4bd523e52901be08983f32abd0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5213572 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9a0488fc06d4af3afcdfd9cf89fd13aeea6b075a64d11221b4c2e065451a67b`

```dockerfile
```

-	Layers:
	-	`sha256:49d6a4654acb847f539b4135d48ed8747e06500d0e5edf70fa112da4a0addb46`  
		Last Modified: Fri, 04 Dec 2026 01:12:33 GMT  
		Size: 5.2 MB (5204226 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9255b0a75f991c1f13fbaa16f31623bcb6692791c3d1939f1eb40df92ca4de3b`  
		Last Modified: Fri, 04 Dec 2026 01:12:33 GMT  
		Size: 9.3 KB (9346 bytes)  
		MIME: application/vnd.in-toto+json
