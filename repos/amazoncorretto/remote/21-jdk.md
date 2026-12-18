## `amazoncorretto:21-jdk`

```console
$ docker pull amazoncorretto@sha256:8f4c6f07eb3e83f9969f04b686411b31b645c07c4bc15fa420b3e10996cad45b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:b0736529343d65ff2a8ab724ab8ff22c3c4397119525ff4e3053e952d4bc1ba1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.4 MB (225389609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70aa2777ed155baa725063fb2fd1ddd083026d9bf7f162c58800590877304d00`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:44 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:44 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:44 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:44 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:44 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21ca03323bab4afda39eb1a211622583665e8e097d6a12e46103083babe0f2d`  
		Last Modified: Thu, 17 Dec 2026 22:13:27 GMT  
		Size: 170.7 MB (170741425 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e4b470be51b55b60d54dfc146751ce557a73acfe1590fda8a7a9d58f6375b1c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5390401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62a9eae82355b9cbae9c9a2a3c31b9e39fcbe5d4f262e476b84c058507f0f4bd`

```dockerfile
```

-	Layers:
	-	`sha256:8a0279e6a4385ae44b42639418da4bc5f1464b15e6b38c37f0f32bc6321d879e`  
		Last Modified: Thu, 17 Dec 2026 22:13:23 GMT  
		Size: 5.4 MB (5379685 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2bf2c8c35f80d4922e8ff47db0d80390df7e98ff3f29aaee998413d83e944a3c`  
		Last Modified: Thu, 17 Dec 2026 22:13:23 GMT  
		Size: 10.7 KB (10716 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:0f7ea89534c78dfc96d9f1c94009f2b8912e10fbeb8091cba833d339cf5fc128
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **222.5 MB (222542887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fad87dc3f286c931789e6d6a5339b7586a50eb08424e459ae1356ae1e81ddd5c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:48 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:48 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:48 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:48 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:48 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2066f0ed232203f14f3ce3a05c822592c1dade6f4a2035d0fb600fff55a244e7`  
		Last Modified: Thu, 17 Dec 2026 22:13:36 GMT  
		Size: 169.0 MB (169031714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0707b00d3fa835582aae978d50c700281d95637dd7345641c1eb567e1266b44a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5389498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1076da0431f8b6012e31d92deb9cf7c2fc795a0a6f580631f12785aa08e770dc`

```dockerfile
```

-	Layers:
	-	`sha256:5742395d76469a0ee3dacb7f82b8cfe27161d8dbb199a38ea5aec1c30975aabc`  
		Last Modified: Thu, 17 Dec 2026 22:13:33 GMT  
		Size: 5.4 MB (5378655 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bdb0501999b0ddf029afa0f9f3fb0550b2e515df2c756f0d163983d77663a8d4`  
		Last Modified: Thu, 17 Dec 2026 22:13:32 GMT  
		Size: 10.8 KB (10843 bytes)  
		MIME: application/vnd.in-toto+json
