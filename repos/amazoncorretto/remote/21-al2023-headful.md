## `amazoncorretto:21-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:1c41d8a20c82ad312f32e86c313a8977d94c8288f701318276233821f5f08535
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:342cfcf455643a19e29f531668dad6c0b53452d7454a69cd6c28b7b29bb25ca5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.9 MB (144867426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9cb28ccaf119d02c527a7371bbd078f8dfcab0e2f2da529833d590640e51a160`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:22:47 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:22:47 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:22:47 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:22:47 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:22:47 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:22:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d43d96ba6ffa74da5d9e38eac3aac7701caa29d0b9932bc7aa61b6832c8e5e7`  
		Last Modified: Wed, 16 Dec 2026 03:23:35 GMT  
		Size: 90.2 MB (90243535 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:52ead7d00ed0bd4b2c7229f6bddf64e07443415a7dd20db5cacf60396714c8c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5279497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52fc247d4598148ae5e4293ad4860ec3ba35d9ea2cfc93d5f2a100c4d7e150c2`

```dockerfile
```

-	Layers:
	-	`sha256:79b6146334db9de922b9ff73ca29d59fbe1d06bde8039cb1569d4a4ecc9fdfa4`  
		Last Modified: Wed, 16 Dec 2026 03:23:33 GMT  
		Size: 5.3 MB (5270067 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96c5b14f97af50e8d39385b46c23454874c8b46e9c9a07e3de33e23115bc9da8`  
		Last Modified: Wed, 16 Dec 2026 03:23:33 GMT  
		Size: 9.4 KB (9430 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:16db6c1d63f17fd852d081b9b8c472404a540ee6ea74554e86710154b799fa81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.9 MB (142867676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25edd6c4eefc99613cc0650ae489522cdab96e64353662cfc786d44444b1c72f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:52:47 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:52:47 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:52:47 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:52:47 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:52:47 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:52:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30612a64ae6c7d2e4963210ec5bd1c50d633103a4b2218accab80458deffe05a`  
		Last Modified: Wed, 16 Dec 2026 03:53:33 GMT  
		Size: 89.4 MB (89379882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:84cf663e9acfb4d784c61534ece9e75d6106e6609ccab81a925e598f5b89d842
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5278396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2757b00f3bfcdd4e5aaf1ad199b6b74a9c4d9784249e7fbfef0bd7a401b70ff`

```dockerfile
```

-	Layers:
	-	`sha256:3289caa875102a8c0e03879f0f448e60b7c5db316cf81beed31dba6077165f64`  
		Last Modified: Wed, 16 Dec 2026 03:53:31 GMT  
		Size: 5.3 MB (5268873 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:279415d741394fb86fa176d418b49c6440764257e453774e1a99defae9be187e`  
		Last Modified: Wed, 16 Dec 2026 03:53:31 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
