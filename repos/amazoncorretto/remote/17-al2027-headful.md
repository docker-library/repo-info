## `amazoncorretto:17-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:8bcc319b14b84368946d872f1c7cfd19a7015e61acf1436936b2f44e12e4d32a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:fb4d7d17156f55774e13703dd4d6435332a5cd9a2c2a2970460d08bcd8f3dc3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.3 MB (129318759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f48cd39b6caf0b2dfa69ec006083c590373c9d242e4e6cebe13903b26007f73`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:57:29 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:57:29 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:52 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:52 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:52 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:10:52 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:52 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:52 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bce8abcc603951941de5638043d28c84c7532e0f218acb2f64bb2c659fa9cb67`  
		Last Modified: Fri, 04 Dec 2026 01:11:08 GMT  
		Size: 83.7 MB (83674412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a75c9fceced5fcbbed604ab8f050da7bdeed8ba73c98b813db0b6ca3ec0d4478
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3161068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ad0dbf26c80a7b57ede948a6846175e45ccf97bd745e9d23bf966479a0b39b8`

```dockerfile
```

-	Layers:
	-	`sha256:7db376f807aa797f6ada8f7f712306895efc99d59aaf9576906486d8b8ba28a8`  
		Last Modified: Fri, 04 Dec 2026 01:11:06 GMT  
		Size: 3.2 MB (3151943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5853cf24321db11e2fc4577b82c8becbb1a179f6691168985c3fa7019761c277`  
		Last Modified: Fri, 04 Dec 2026 01:11:06 GMT  
		Size: 9.1 KB (9125 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:91b14a083161a4ebcafbf7394fdc33035572ee439501b945ed02a81a52961558
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.2 MB (125215435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:471c5870cb040c50d207c7991fc7dee2307bceae08b81f09b79f70c49a556bb0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:20 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:20 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:38 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:38 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:38 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:10:38 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:38 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43340777945a5c22722f11dab6995ccc9ce990bee955c77229ccddf4609ca897`  
		Last Modified: Fri, 04 Dec 2026 01:10:55 GMT  
		Size: 82.6 MB (82569228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:718f80306615339542b9a13f045fe80242ad3275ba952d3fcce57aad730550f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3160477 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a47b55b7e1a80b93dcdec2cc55066f818ac7af3277429e76c9bd5a18949e4ad`

```dockerfile
```

-	Layers:
	-	`sha256:8e1ba068f3cd109ce9de3e1311f0745eaf9783dc56ce3b2adaa78bf9a03b9494`  
		Last Modified: Fri, 04 Dec 2026 01:10:53 GMT  
		Size: 3.2 MB (3151270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:028025528e52bd6757600371c88370f581b4350a359ebba6281021946f684e37`  
		Last Modified: Fri, 04 Dec 2026 01:10:53 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
