## `amazoncorretto:27-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:931fe714a66f1756ae4345fce9c7584378fb8dd6d8fa2affc01248d881bcf3b6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:247f93ed8286e806553827c596591e7627688cf7826bad6bd915cfa449587f05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.9 MB (159864097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6075d218a36c41b8cc77cd7962d6ee06dd7a5140ab99131fa753435f6bf5b1c6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:48 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:24:48 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:24:48 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:48 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:48 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c8b87b0c25f4b3124abf97a7da9741fbc83b7d9db054759f249623ef035a238`  
		Last Modified: Wed, 16 Dec 2026 03:25:32 GMT  
		Size: 105.2 MB (105240206 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9594f42d9d0800f681fca3848e4610d7b5a75006102f348499f8d705ce63683e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5258805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbb0d5f743446f9f84713b208a717c770c1d4d6fda9e96f121b76e05485aeb47`

```dockerfile
```

-	Layers:
	-	`sha256:1410c04315c56b6addab93f4522beb55cfdc079172709f5f6c599b0812832407`  
		Last Modified: Wed, 16 Dec 2026 03:25:29 GMT  
		Size: 5.2 MB (5249550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7ebdddb70e2c50419fa127706f70b579b45b8998b859c870fb367968f3af1ac`  
		Last Modified: Wed, 16 Dec 2026 03:25:29 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:dac77d5c668be8637ac67836d0b2db23f7b9c9150c69cf4fece9e173035c39ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.8 MB (157782927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ec10b64bd8e9c7ea05166477d71a8a4b24203c541e9e3fac40897f3e2488532`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:54:05 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:54:05 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:54:05 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:54:05 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:54:05 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:54:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0a7806fb1aa4fd6de1e41c7a28e9b7589432230720c93cd4f8c09a22093cf45`  
		Last Modified: Wed, 16 Dec 2026 03:54:54 GMT  
		Size: 104.3 MB (104295133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:86a6f4aef323bcdf1f69ffb77ea853df381be3e2cdaea8d3ac0cd1f903cc4b2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5257705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b53efd41b3b5d44314d664b1b6b735e5460644153c91d515ad43bb238d447aa`

```dockerfile
```

-	Layers:
	-	`sha256:0b4bc48258f6fa69cd42270bfc191763a32c71a14db792328509439f6c9e340d`  
		Last Modified: Wed, 16 Dec 2026 03:54:52 GMT  
		Size: 5.2 MB (5248358 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d6fcf6b1a89e59a78dd7a13764b377c9e939e6a803d42ee42fba3487bab79c81`  
		Last Modified: Wed, 16 Dec 2026 03:54:51 GMT  
		Size: 9.3 KB (9347 bytes)  
		MIME: application/vnd.in-toto+json
