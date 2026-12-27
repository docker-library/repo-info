## `amazoncorretto:27-jdk`

```console
$ docker pull amazoncorretto@sha256:eee9412d02d0755db3fb2593067106f77a0a8430054ac962161c8f0a364d58c5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:a6b513f4c6f42a05396e7278fee7aa79e97a35ec6663ec58321a83d6bc16ece2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **246.7 MB (246671769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2551311a8beb826e93550045e0e9f6f5a72b06a33dabaca6ed8e524ac44f5613`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:24:38 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:24:38 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:24:38 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:24:38 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:24:38 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:24:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48329221872f71a4ed5e692e630887ed11cc6c1f4598d9b0d1e575a44674014a`  
		Last Modified: Sat, 26 Dec 2026 23:25:24 GMT  
		Size: 192.0 MB (192023616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9bd0948fb5ae04493d9f468ffc2c44ae8032c91b1b68090072851b37e0a23d97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5393727 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76007d63fd3f25e9bea7544a43fdb62ba0eb36fa98ac0fb7f26c7159d2112185`

```dockerfile
```

-	Layers:
	-	`sha256:f072c602fb6e5c6f582fa8d6d41d055976070016046e553be2b85ae41c054f27`  
		Last Modified: Sat, 26 Dec 2026 23:25:20 GMT  
		Size: 5.4 MB (5383021 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:76a266118434737670bccd8c621512850fee646f2e1e8d889e9ebcc30043b4bb`  
		Last Modified: Sat, 26 Dec 2026 23:25:20 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:1b5ece70391311898f34296df51795554c62800846fd7363ebd7a1d346633315
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.7 MB (243704255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75b5325ba5e3f142fcfee0bbdc49ae0ce34d85d0149637fd72e80cd9f2c081b4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:31:45 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:31:45 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:31:45 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:31:45 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:31:45 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:31:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ea879e417866ce7840f9c133b9e52f1f20d1e18e3d259a13a077d13c29ec0a5`  
		Last Modified: Sat, 26 Dec 2026 23:32:37 GMT  
		Size: 190.2 MB (190192629 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:eb6f5a19767f70d35ddbc1f1c9f5ba8c6073bc1dcc4543b9798297665eff9018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5392826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ef654ec8a7558327120c7225422fe833703c9ab379de2f9ad5eb5f168ca0927`

```dockerfile
```

-	Layers:
	-	`sha256:fa32fe78d95786e5619ed9e7ac4ec430805aeef6dd7b33ccd05e4c01915e4dfc`  
		Last Modified: Sat, 26 Dec 2026 23:32:33 GMT  
		Size: 5.4 MB (5381992 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0b59120f58bcc732780e449552b61a98ce66abd40d027659d177516f8acedb03`  
		Last Modified: Sat, 26 Dec 2026 23:32:33 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
