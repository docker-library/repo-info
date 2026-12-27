## `amazoncorretto:21-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:bd247fab9eef7fb06c9e8c23c5ca9ad4c068cf2d80c008930124d3f0c968b894
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5b7d3ae9ff3b8049d6e5b0b855edc41faa953212b54ca7d8031b351ec936533f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.9 MB (144891850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e10037efed763add1b8516821b325c7162cc068fa935736d69ebe4aa3a47224b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:22 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:23:22 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:23:22 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:22 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:22 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae3c98f594f76e149fd99a678070e30e8d5f89b4bf0e5357fbffc248564e63a5`  
		Last Modified: Sat, 26 Dec 2026 23:24:02 GMT  
		Size: 90.2 MB (90243697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:459e727801aa10239c84e1bef54fbaf368e49803ef04315a9e28329d39e93444
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5279500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c4bc268a8de5d20c9ce09f17127349a3a4125c191236327de119367a9441c39`

```dockerfile
```

-	Layers:
	-	`sha256:f0b9090c49e9fe81a65ceea749173034b3eaf454ff8d4c4fb933b6a19ac570e5`  
		Last Modified: Sat, 26 Dec 2026 23:23:59 GMT  
		Size: 5.3 MB (5270069 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff78611142d4a232df545f7f80c9ae4bd196345d5df827e3c8f7e76488c28981`  
		Last Modified: Sat, 26 Dec 2026 23:23:59 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f46e53b395884286843e636c7e6ca4ed8204f5395e375b3e0f8b8d6af62e867d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.9 MB (142892133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:602c2ebc13edd9801f734ea10e21e31c691830305a660a6d1dfbc1ac3894e069`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:13 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:30:13 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:30:13 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:13 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40b6c1940fb71b30cc176e717b860f7119f81550c1abd160f7e80e3d3dc20237`  
		Last Modified: Sat, 26 Dec 2026 23:31:03 GMT  
		Size: 89.4 MB (89380507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1516138dfa7445be622fffc3615678526e3df44accf6f96f03e8e479cfea3024
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5278398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b2f45312d9c35de87582554c1333dbc416a74bc2f986717e54261c4a065d248`

```dockerfile
```

-	Layers:
	-	`sha256:cf72030923c37d073dccc43fe8fa41c78bb3207a264d711642e0a3e40e33e56e`  
		Last Modified: Sat, 26 Dec 2026 23:31:01 GMT  
		Size: 5.3 MB (5268875 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f0419fe6992b422c522f7fe7155843a7ce6a1b2d34cb39205b7429bc8e722b10`  
		Last Modified: Sat, 26 Dec 2026 23:31:01 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
