## `amazoncorretto:25-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:f9d249d44c19bb91247fca66910b2b1dfa68a16b32da19c04d9a30e25ddb7aa3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:587d2d952911eec6281a7e12fea06ac3297098c7c9c84b36dd3bb9147f8b6786
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.2 MB (159197867 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:944b73cca5169065e572adca489f0adc3dd4fa8c3e6b8733f10c045bd3161fee`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:09 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:24:09 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:24:09 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:09 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:09 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4e74d54795c1aa6d19fbaa7b76008edb9ac2cc62e55f65304d6d28a1feaaed6`  
		Last Modified: Wed, 16 Dec 2026 03:24:55 GMT  
		Size: 104.6 MB (104573976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f23bb43a5a1a4a2abbb8d41d8c1fd8b814ecf5b28ba5e97e520d063d03a242e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5289428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34f4dd1237ad5fdd1b3653ca4eb4919dfe3a852dd501202bc0ad081e1a1e78ff`

```dockerfile
```

-	Layers:
	-	`sha256:3367bfcd18f77fec9c7f6f56518edbbf9ce776b0df852349abe0672f1cde8fcd`  
		Last Modified: Wed, 16 Dec 2026 03:24:53 GMT  
		Size: 5.3 MB (5280004 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cdd752f77c64b0ffd06063ac484200e08e2740a3e6ed70eadee53b781dc7ced`  
		Last Modified: Wed, 16 Dec 2026 03:24:52 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:9637337e3bb45fc3785b958421e253e45baffcf3e852f4cc3741847bac08c734
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.0 MB (156991851 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a4f6d123e1c80bb64c29c063308f6f06e7fcd8a544fcd45b862660223941237`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:53:28 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:53:28 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:53:28 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:53:28 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:53:28 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:53:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f8ee4597841f8aba2c8d79b7906ffad7104da05755862cc6036d5b633184611`  
		Last Modified: Wed, 16 Dec 2026 03:54:19 GMT  
		Size: 103.5 MB (103504057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:79a12a6fbe632e069cca47793e14b20bf8e47d4eab21b038c5d5fd0089545f3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5288335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f0d8a2e589b14811b53b39d4c4ce71e8ef79a2b65e46c13ca3883abf61772f5`

```dockerfile
```

-	Layers:
	-	`sha256:8441c1fb5a5dfa8e371065527c985c13bd567f2606f97d32a186aac5414727e7`  
		Last Modified: Wed, 16 Dec 2026 03:54:16 GMT  
		Size: 5.3 MB (5278819 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d56b401132188ff446774f3288ff4ed09c7f8c068edc76359a8b528bb9b6af5f`  
		Last Modified: Wed, 16 Dec 2026 03:54:16 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
