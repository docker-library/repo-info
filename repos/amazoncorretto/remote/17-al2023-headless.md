## `amazoncorretto:17-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:125c6992b9e3a8cfb1ce51a0c8aef174d04376f2cf85b969caef7db354c649a6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:1afccae30079785b3fe9b86c38757e96d0b619ad8b13fb133f19770dd5012d3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.3 MB (137251160 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0d05aa862b463d1feb02e767af173deb44709a25537c2788cc2555b4d948316`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:36 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:36 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:36 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:36 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:36 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6462bbac8b9990acbefa57990364fe9ab5882307bb0a731e41d522c833c142d6`  
		Last Modified: Thu, 17 Dec 2026 22:12:17 GMT  
		Size: 82.6 MB (82602976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c954719617ad093304d5db5a799a4d62d627beecbf3ee3c465eb3c5277c23077
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5250524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0d9b7af33545f2084ef8ae0e05f8aca682b38e02e6095fde2c7da25b32ea042`

```dockerfile
```

-	Layers:
	-	`sha256:388c4b0a6822e1d4404b6aad9b009b132e0d783347cace705d51a0d7e1878508`  
		Last Modified: Thu, 17 Dec 2026 22:12:16 GMT  
		Size: 5.2 MB (5241262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a96270c975c58df2ea09c7473736f73e808cd0e5916825b689e76b7e626e7497`  
		Last Modified: Thu, 17 Dec 2026 22:12:15 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:78d87f4e7cf65f2675b183f45a4a6a1a4b6ad5e65c4f2fd2f9e50dbc2c227b8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.6 MB (135561910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef2a3047f449510850fcd1b7f2aeee3f2961de464d98b6db9e5333abe587c0da`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:41 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:41 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:41 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:41 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:41 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db55915ea98c937b480e2cb5f5637f38362aa7c5cca68ff4e827d4a65f45240e`  
		Last Modified: Thu, 17 Dec 2026 22:12:22 GMT  
		Size: 82.1 MB (82050737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:62df6c932431e89f33c07d948a4b52a1ecdc9d1ddaaf00d2634d15495cd979ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5249417 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad386525701cd527e9b5350808cb3f2f3746d95089b5922d694dca623a8bf9fd`

```dockerfile
```

-	Layers:
	-	`sha256:c6d7e5a191a1854724bf425cb0ba59ab2a0419f6845e9e8ab269b9bc1d7d587a`  
		Last Modified: Thu, 17 Dec 2026 22:12:20 GMT  
		Size: 5.2 MB (5240063 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b87e80dad632cbf4c367db52df0100322edc2247f1dc6638ece13abb62d252c8`  
		Last Modified: Thu, 17 Dec 2026 22:12:20 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
