## `amazoncorretto:27-jdk`

```console
$ docker pull amazoncorretto@sha256:658f58c36a91b8f81a6867356048b360c59cbd8242d6a0e8f0ed2974d4db0ee2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:96d55dc4c9c80c9c5760837c210dc01fa572441694054b921b8c8f414c3bfb9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **246.6 MB (246647661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:395b70a14dc591dfde317daf32ae4645d9541afc1ab87f7268eae4399bd29775`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:49 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:24:49 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:24:49 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:49 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdff39bb4efe5bb8bde32be9524ccac04bf275c15f08d44e45006778fce8592b`  
		Last Modified: Wed, 16 Dec 2026 03:25:40 GMT  
		Size: 192.0 MB (192023770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:96a5dfcb35f10b45df927471fd3fe6bcb095b2d13b2f0dde0397312b7b042547
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5393725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f55628a22e475f9aa1ad0f6009a0856111295f1e03f9ab8870f132f46de1a8e`

```dockerfile
```

-	Layers:
	-	`sha256:c1190f7282ae4713213abf9493a62b897bfd12fb0f4e22ca58006353fc96188a`  
		Last Modified: Wed, 16 Dec 2026 03:25:34 GMT  
		Size: 5.4 MB (5383019 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a559eda195d253c68089bcedddb3b62ed8196ec713a906203c4dd83630032597`  
		Last Modified: Wed, 16 Dec 2026 03:25:34 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:9098401954852c0e3768afbda34eb310e8eb95d325f9aa986825674d7f56c6e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.7 MB (243677978 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b1cb56cb318466d3a707174d4a34e847b1afec0315112f3a260230fe1dba2c1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:54:02 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:54:02 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:54:02 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:54:02 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:54:02 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:54:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eed60532bf2e48ce4617ea01888f7232e9ecf8868916a714121606af0e2f573`  
		Last Modified: Wed, 16 Dec 2026 03:54:54 GMT  
		Size: 190.2 MB (190190184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:36eb3b03aad6c5920ca2fe8a1b307aabdd1f969017a7f7472a815b883294f837
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5392822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85d1026f845b604a319a7122a1948407bd2e588fe56bfe5e5c8ccc3e1752ef1d`

```dockerfile
```

-	Layers:
	-	`sha256:b53750fee54bf839410b3433b6699cc3c2296ccf9d3adfa863eab73ba9990389`  
		Last Modified: Wed, 16 Dec 2026 03:54:50 GMT  
		Size: 5.4 MB (5381990 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7ad3c0195c565d1fa21ce611237a30173c548d3306f31059423738ba197e47c7`  
		Last Modified: Wed, 16 Dec 2026 03:54:49 GMT  
		Size: 10.8 KB (10832 bytes)  
		MIME: application/vnd.in-toto+json
