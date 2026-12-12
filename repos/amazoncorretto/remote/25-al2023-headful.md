## `amazoncorretto:25-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:bf799d97cca126eb8a41eae3c34b95fcbfca3a9c9470cb9788716bf5ca19b842
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:44b36483aef2a02e37406bc7a9a7892d312ad2aa95c14217ee39e275c71d687f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.2 MB (159198070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d6d9e2903d7caafe073809f7a60b94a87889142d34489cbdec76aa5652ffda6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:59 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:10:59 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:10:59 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:59 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:59 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5acc85cf15a4ba07ea59c743961e5cc640c486aa0141122ed444d2348f827c6`  
		Last Modified: Sat, 12 Dec 2026 00:11:19 GMT  
		Size: 104.6 MB (104574179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:961d2de3fa65b65f24aa25d48cfa690f402a08ce04a10b25a9cc94bcc68e42c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5243632 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbd51161dcef7e387cbf23f0a4d6a3a71588f82c50a0c4cf6f755a34c4b949c6`

```dockerfile
```

-	Layers:
	-	`sha256:0f933a585b9dd2ad9eb268bdcedee40644b2d1437e9317987e6ba3ac3d9d38c2`  
		Last Modified: Sat, 12 Dec 2026 00:11:16 GMT  
		Size: 5.2 MB (5234208 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bdb4216e346d5b75ae0ae8ffdf1c2189530d27f4e672a0d0e3ba16d4d1e55b11`  
		Last Modified: Sat, 12 Dec 2026 00:11:16 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:e5423edcc0902ff233db36484f22f1513ac6d268a0efa8ab68824a254810bc26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.0 MB (156991842 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd5dadc036f2f254319774a15eed8c8b6ce94d6beb57aece213b7b3dddb45ade`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:57 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:11:57 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:11:57 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:57 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:57 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:585ef90905735cb942c53341cd60db35e21acbd599d27fa33a38d3c7fb43ff7e`  
		Last Modified: Sat, 12 Dec 2026 00:12:18 GMT  
		Size: 103.5 MB (103504048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:773b6e25bc0805108d0e00a96e99edf2db1e1817b83f3cf8b34d4a267e0155eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5242539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:287dfe04ebe422042a4c8addd468122bbb3bbd597a92a9dc23787b8d900dee8d`

```dockerfile
```

-	Layers:
	-	`sha256:e60ddfb204baee04416688d57d71f15fb01c54094a6c6e139fc9d05c68b58095`  
		Last Modified: Sat, 12 Dec 2026 00:12:15 GMT  
		Size: 5.2 MB (5233023 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0309bdf8d1f3c6d81799977bdd58d4c758b935266972f1e7894d5d20c5fc3f98`  
		Last Modified: Sat, 12 Dec 2026 00:12:15 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
