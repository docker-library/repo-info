## `amazoncorretto:25-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:041717700e8469b26cbc9cef74db5f5610bcd4516e54458db1a55d29677f7aa4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:917019c3ed15db99f9ae7c385fbfb7608e7989f721f43e779a1d8d49e185d67c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158469384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7db4512348ae56626e4c3b66129754a0506fdab4cfdfa9a43bf2983114bb107`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:23:39 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:23:39 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:23:39 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:23:39 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:23:39 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:23:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5de22d7edbc0289b67632cdbc65aef9a015029062c4675c55489360bcb1121f`  
		Last Modified: Wed, 16 Dec 2026 03:24:28 GMT  
		Size: 103.8 MB (103845493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c717a4d902524047967c0e521205978d253be3e4669a91cd5545d0daa1235b5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5262081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9ed8a29fd1cbcb41aa34bc36ad53b31b27a7c4e40f2188b412f3d579d45e8f8`

```dockerfile
```

-	Layers:
	-	`sha256:77e39f8cb82b628a697ddae126815dea3c2d44c72e558036279095cfbb874981`  
		Last Modified: Wed, 16 Dec 2026 03:24:25 GMT  
		Size: 5.3 MB (5252827 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9df09bf6f6229de7e3e3161638ea12bad2e6fe65680dcd4cdffbcbf069a859e8`  
		Last Modified: Wed, 16 Dec 2026 03:24:25 GMT  
		Size: 9.3 KB (9254 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:bca80237086a093bab5f0eefe9dbab2c2324836a770b3626d36383b7a48c206b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.2 MB (156243255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3cc1e29b03e6f164d8bb7660f3b2420d1803a1f218be5d2ad1a4400531f2ed3b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:53:05 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:53:05 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:53:05 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:53:05 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:53:05 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:53:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a054ff0c7a4db9d99b4b2f3f0033cad7b57ada9dd935898ce881a446fd936236`  
		Last Modified: Wed, 16 Dec 2026 03:53:54 GMT  
		Size: 102.8 MB (102755461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:85146bf155f5b28fd328940317b09b66f8d64ff64de51aff388e5f2aed020c14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5260986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69d3d182c8251941322b027682fe321d6bf0fab623ae6214a9d314314a7b2f24`

```dockerfile
```

-	Layers:
	-	`sha256:4bb92546e8116987ec1536b1a196b2b39ebcb9537572902b9e00e1f8ef6c58f3`  
		Last Modified: Wed, 16 Dec 2026 03:53:52 GMT  
		Size: 5.3 MB (5251639 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:435de5ed1bb13b52559f1f0f3243bcfe33234973a95e6d36b207991acce51d1b`  
		Last Modified: Wed, 16 Dec 2026 03:53:51 GMT  
		Size: 9.3 KB (9347 bytes)  
		MIME: application/vnd.in-toto+json
