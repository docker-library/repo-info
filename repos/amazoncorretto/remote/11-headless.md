## `amazoncorretto:11-headless`

```console
$ docker pull amazoncorretto@sha256:dd6714d3d0012e4eeb296130e6b0932d43d5ac50f9deb65d3a13dc55d774239e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:9daac15dc9818e3551cb69ab937b4801c303c74c3eadcd8ec0e73c1b0b3fe52c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.7 MB (130715926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c28d142d3f2f80e3116cda43cf9231cccce2810b77ac75268a06d4af90fbb3fc`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:03 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:03 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:03 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:03 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:03 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e16d99f26d01866783cc8a0871cce09af213c273f2606397ff51f2c324201c`  
		Last Modified: Sat, 12 Dec 2026 00:09:20 GMT  
		Size: 76.1 MB (76092035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:36c05be15ff86a8dd995c432262c31be31f3e73043b6c420e58a69c34d4cb2bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5219484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac60d0c3957ea330fdf2dce5025b3968737c52b2bcbf946e569d97a0a9ae7d82`

```dockerfile
```

-	Layers:
	-	`sha256:95b65d6aea3e56badf8269a53dab84bba98ceb2eaa156cf524f9ca7ff9189358`  
		Last Modified: Sat, 12 Dec 2026 00:09:19 GMT  
		Size: 5.2 MB (5210322 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e15f90e1e8b8fc3dd6386bef5f94abd7ba5950d8109a257bbca5e1d1c786d633`  
		Last Modified: Sat, 12 Dec 2026 00:09:18 GMT  
		Size: 9.2 KB (9162 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-headless` - linux; arm64 variant v8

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

### `amazoncorretto:11-headless` - unknown; unknown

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
