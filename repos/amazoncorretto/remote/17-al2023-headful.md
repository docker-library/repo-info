## `amazoncorretto:17-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:afadfb98aced3993902ff7340cfe0d82bb83b76a0b57df44278e9f452245c179
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:03bd49d8b7fb55d38fa1dc18ff6ddc120e7659ebf9d9853039b48061dbde207a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.0 MB (137972422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91d00aaa5e345388135551a20212d2b0509aaa994884975431a0debcfbdd6bf4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:42 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:20:42 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:20:42 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:20:42 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:20:42 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:724d439b3b1a823b556b4109b96f839e6f3bb9ea4fa3bc14b9db7945feea874c`  
		Last Modified: Wed, 16 Dec 2026 03:21:28 GMT  
		Size: 83.3 MB (83348531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c98bfe2954c92a64177a7c7fa91a081b4c399e081382cf6d42cc7b43aa2cfde2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5277871 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a5a6bf0d7dceee8b16bbb7c125d9f2b402fe015a2b3209e5b9e48465b35fbbf`

```dockerfile
```

-	Layers:
	-	`sha256:a48df72d43e8a524ea219d3db4b898b022537a8160fc3580afa6b42a74cd61b5`  
		Last Modified: Wed, 16 Dec 2026 03:21:26 GMT  
		Size: 5.3 MB (5268441 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be9a92242eb5332513784b0bebf268635faa14ec6fa0942b7da919feeaaedadd`  
		Last Modified: Wed, 16 Dec 2026 03:21:26 GMT  
		Size: 9.4 KB (9430 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:42e7984551a46bd40fb1d15cd8de8ed300f78cbea9a1000b861e9c60b6b17823
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.3 MB (136279598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cd829a86961531a2d3c8e15da8171fb3f8802edb0c7cebaa278793b5c59e7d9`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:51:41 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:51:41 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:51:41 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:51:41 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:51:41 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:51:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29ba6dd4135b8b608b009d2060135d3a44396d686ec992cebce600b20cecdfbf`  
		Last Modified: Wed, 16 Dec 2026 03:52:22 GMT  
		Size: 82.8 MB (82791804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ec0137723064268d9a43dbd9dad4d9b3566d7c34139196120153ec06cd8098e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5276768 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e0dc2a1fa743d468caead787447f2f118ae1c840f27657f31ec80e61fa1fa04`

```dockerfile
```

-	Layers:
	-	`sha256:fb469fc6b6339d164efe19a81cc3f669e37e73b8524433228309d483b18854a8`  
		Last Modified: Wed, 16 Dec 2026 03:52:21 GMT  
		Size: 5.3 MB (5267245 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:74134aaced07ae9c06690ba50204834ecb40841bd78ba203e4c9ff76cb5c9fec`  
		Last Modified: Wed, 16 Dec 2026 03:52:21 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
