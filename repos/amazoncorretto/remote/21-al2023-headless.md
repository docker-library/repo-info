## `amazoncorretto:21-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:1e05f950e4f9317cd5a89461c0a9620e3168fe00c0ad18cc0a58afa79fb8c779
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:38ba72355f15bc962dc05933071f722d8afe158882a673029a3cf36c2ac99a2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.1 MB (144135108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67c21989fef3c9114026fbd026f22c4647e6d84a8d04c748445cd1e7bb926d4a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:46 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:46 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:46 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:46 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:46 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6337ed286717ce762dccd401315ed06ec7bd6ef290000fb016a316afe04ad02c`  
		Last Modified: Wed, 09 Dec 2026 22:12:03 GMT  
		Size: 89.5 MB (89511564 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:63726c141fd473ea34db5967760f895e1d56f132e3521aae9c65bb854f6c2580
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5208102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7265ce7030515aad861ed98aeda1747651e7111db617de662eaf6fa3db67b388`

```dockerfile
```

-	Layers:
	-	`sha256:bdc4ceddf51d2c641c12f86aa1da88f585c43ea0b5f0c5187d99b89a514ab110`  
		Last Modified: Wed, 09 Dec 2026 22:12:01 GMT  
		Size: 5.2 MB (5198840 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:59c32c04b74df095f7f56512d52eacf8ba201a93bc015a92a984042ea3e82ce9`  
		Last Modified: Wed, 09 Dec 2026 22:12:01 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:64b0fd8773eff6f55245d5794421f16499944625c44eb33c4a1c2d1296e9c08a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.1 MB (142129971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c5be47243aedf44b02b9b203c44f97e38206ce19da3a8063ec4a9a5ad4a05f2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:36 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:36 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:36 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:36 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:36 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4542fc82bc041020879be1c86ef5ea02159fb95e6d7a817da8d2a5b405b0f9f7`  
		Last Modified: Wed, 09 Dec 2026 22:11:58 GMT  
		Size: 88.6 MB (88643684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:69b5c15f600a70039781c447fc7a1bc40a05eb1531fa941a86930fa6a3bc4018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5206997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4a7f8515abbc6d6efcc6b96fb05588b1fb7778edaa2949a6dab0c544eb9ce49`

```dockerfile
```

-	Layers:
	-	`sha256:f8fa3b4cb5b6728b720885e6dc66661096deffa41caba704da26e3c76f630a50`  
		Last Modified: Wed, 09 Dec 2026 22:11:55 GMT  
		Size: 5.2 MB (5197643 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7135e4a3c545da20cb2aaa869ff76ecda09571b21871943c7b49be8b2b40c93a`  
		Last Modified: Wed, 09 Dec 2026 22:11:53 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
