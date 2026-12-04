## `amazoncorretto:17-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:b6499153c292777c2b4e5827eda32e892a2a1eb00a399c14ac955e5deec08afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:df9baca48d58efd82b404c6f56032299479f2f0776e30ebab387179ed11d1b54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.2 MB (137167345 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f27c78c97657d05d4eb116d523897a0514319472477b1765a56ba26aa6e7e1b8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:48 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:48 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:48 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:10:48 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:48 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:484ce41d9dd33ac23733899816b198a9ec19a8c1af267b21b713ad338d9b7aa3`  
		Last Modified: Fri, 04 Dec 2026 01:11:06 GMT  
		Size: 82.6 MB (82601511 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9af0b0e46afe744da5222815d86f1971385df8ef55a4bc69edbf249d6edd5b87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5206390 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0db6ddfe1200e0170a3a2fcc8f8e5cb550ea3c639b23473389746c1fd7f9739`

```dockerfile
```

-	Layers:
	-	`sha256:1f36e29150553b96a79ded3d6a6a7838cdc9a8034eb9bae5681330ba1eb0b642`  
		Last Modified: Fri, 04 Dec 2026 01:11:04 GMT  
		Size: 5.2 MB (5197128 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b5463f064c5454235908ee634f9cd35581fdfd55bbdde7c3a70b5060cbe5cb9`  
		Last Modified: Fri, 04 Dec 2026 01:11:04 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a38141c46d079e080bd5ead947e08d789eab002fb9d33bfde7bd53e48207472d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.5 MB (135499533 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8d5fcd8eba1128698f7a788dbaed04b9efb6a21b285120b6eab9dfbdd28b519`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:32 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:32 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:32 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:10:32 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:32 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6be928d5b27b2ace8ceb88ab7c04d8a3ed3574faef017c20a545e0b95ecf06e`  
		Last Modified: Fri, 04 Dec 2026 01:10:50 GMT  
		Size: 82.1 MB (82050164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:25d91e6d04acf20c5537231743f424842c3278ff26921c6af2eb18ee74c5cbee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5205283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aeb90f385c8b34e37b16c35637a21450952ba8b293482e92bdf970a8eac5a7c8`

```dockerfile
```

-	Layers:
	-	`sha256:085ca513223a190af0ac3fea88d7c9a4fee94e43418f45ebf2057bc24a105244`  
		Last Modified: Fri, 04 Dec 2026 01:10:49 GMT  
		Size: 5.2 MB (5195929 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d3ccbdff13b2992d33b737b4117dc21c8a1999d2cc34ff5302a32caf1a87faf`  
		Last Modified: Fri, 04 Dec 2026 01:10:48 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
