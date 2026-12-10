## `amazoncorretto:25-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:89993d83bfcf7ab34034c3ee8dc0c494428e58f574a18a13dd6a48bc6e83e80e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cb27fff1d88b106f3ed0dfae301b9f672f843fc9ee33f99967e3e002c89688d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158469621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:319b849d488eea0522f8ccdf7a125ee5f53b6e5b40e56d26c7a614a13cfe4386`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:11 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:11 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:11 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:11 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cf5df89aa7949d3f6211e5f6400d2d66e078c88e022f75f4405b0c375633b83`  
		Last Modified: Wed, 09 Dec 2026 22:12:30 GMT  
		Size: 103.8 MB (103846077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e71bcd41cc828728de5244ffe0fde393aa5379ead134d09d63682211033188f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5218036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4286d49d7d949ccd468bd8aec556187c6ff33af0787d023515a174f7ac4730ef`

```dockerfile
```

-	Layers:
	-	`sha256:aae12c2f248514ede613d309aebec371e7abfadec290dfac8e70a1ffa85337e4`  
		Last Modified: Wed, 09 Dec 2026 22:12:27 GMT  
		Size: 5.2 MB (5208781 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4ced941756f69164aa85205087f77c9c470a3b47e4cb364f98701fbc2bd0085d`  
		Last Modified: Wed, 09 Dec 2026 22:12:28 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:4bd0b5688db4b0896f08a03f22846550c7846cf25a281ca5e21debc6d0e95437
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.2 MB (156241976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8f9a060732ea5818e3827aea34f668bc69860a2b7403724da2eb2234c0f6ede`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:01 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:01 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:01 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:01 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:01 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af9c3f8c87fc29548ec2555c9c9d872ff202d7ed6db7dc3973160e545f3a239c`  
		Last Modified: Wed, 09 Dec 2026 22:12:22 GMT  
		Size: 102.8 MB (102755689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:479d812e805519818491014135f52987cff01a47eb1b808ff0da62b0dcd9037f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5216939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58a5de7129fefe3ded3a561e19c8997cc492be9c1b1c15819782341542107c56`

```dockerfile
```

-	Layers:
	-	`sha256:b0c33df4aef96648b5cd44e4fb1134d4700558468501e1833fcffd19505efc0c`  
		Last Modified: Wed, 09 Dec 2026 22:12:20 GMT  
		Size: 5.2 MB (5207593 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f93c710c352c688fe241edce9fd095fce94a1cef65e953de1350dc95490c9810`  
		Last Modified: Wed, 09 Dec 2026 22:12:19 GMT  
		Size: 9.3 KB (9346 bytes)  
		MIME: application/vnd.in-toto+json
