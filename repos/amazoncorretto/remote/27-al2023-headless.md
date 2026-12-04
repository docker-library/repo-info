## `amazoncorretto:27-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:4c16a430540f081e441a336db2d062169d843bedb7339a767b8707d66875a792
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:fa577b395274733d37fbac746835ad4f304a65a7ac342f8e05f052f9fd67bb9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.8 MB (159805289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6c86fc63886178781b00a51cc02696d9f6ba6ee9f0b1e036a121757b81f3db3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:56 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:11:56 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:11:56 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:56 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:56 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a54613f5df519588120486d4580e70b6701540879cfaccba0e8485bc52a5394b`  
		Last Modified: Fri, 04 Dec 2026 03:12:14 GMT  
		Size: 105.2 MB (105239455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:123c203368c9a4da264d7ed5c412e3c4af125eb9978d54085058571e37b38624
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5214672 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eca97c47d8eac073bcc3fca2720126765d3371936ddc6004d9f310f10d179b75`

```dockerfile
```

-	Layers:
	-	`sha256:5c468e84d76de57576b3e5357601a93d4ba72ebc44a86fb0c9b643cb7e00fca9`  
		Last Modified: Fri, 04 Dec 2026 03:12:12 GMT  
		Size: 5.2 MB (5205418 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cc7c905e73029c0cf9934654d0d29f1e6860eed6f16fe3484900bddc6c5812a9`  
		Last Modified: Fri, 04 Dec 2026 03:12:12 GMT  
		Size: 9.3 KB (9254 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b8998990e356d056c183f734e6f75bff2d4865794bd03893f1047686f49a0894
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.7 MB (157744597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a93295633921146d3c43da5219568ac5fea323ca5162568b09220538f9de82d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:08 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:12:08 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:12:08 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:12:08 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:12:08 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:12:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6091c7a8a31d3c48f274f47d1088d6d6df26f98e83131183bd39f3204ac8782`  
		Last Modified: Fri, 04 Dec 2026 03:12:28 GMT  
		Size: 104.3 MB (104295228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2eaedb78d45e4975b3559c4ad416c04900c73b5360a1fd6faa652abd8401bd5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5213573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66e41c64703727d2cc40cf83eaababb0498f52f92688e81782662d79d95bad41`

```dockerfile
```

-	Layers:
	-	`sha256:148c1f166278771c38a2afccb5c3ba6f5913ff02f15e920e1b9fa9e49cd0d985`  
		Last Modified: Fri, 04 Dec 2026 03:12:26 GMT  
		Size: 5.2 MB (5204226 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4458d268207b8d28452bf20098b5c0bd1f2d60c48addac0dc5f0b7cc22b65904`  
		Last Modified: Fri, 04 Dec 2026 03:12:26 GMT  
		Size: 9.3 KB (9347 bytes)  
		MIME: application/vnd.in-toto+json
