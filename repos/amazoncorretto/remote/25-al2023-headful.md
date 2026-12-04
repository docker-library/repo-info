## `amazoncorretto:25-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:2d3ca918124aec3fb7c048631c2e73e37daa11753cd6d7cdc871b7d41ff79226
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:1765375ba84ea5e0d83695db9138ceea409392f70185028e8823b5fdd8a7526f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.1 MB (159139683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c17763e85d8d8908bfcd7edb93f7ada2245d58e54c71aa06780922fbeb38d16d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:54 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:54 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:54 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:54 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:54 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f1cd50bf313c25fbe625fddde508de8e3e4e2cc8d08e43c341c2e3b444942b9`  
		Last Modified: Fri, 04 Dec 2026 03:12:15 GMT  
		Size: 104.6 MB (104573849 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:acca622412f503c63dfdd2f2e2036a1cd0a7c1f98a724dae6130e9b9ad8769bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5243546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05c4d786330273578f06d6b70f7435ca097f9efaa6fb0a5555e73c4e98e94fdf`

```dockerfile
```

-	Layers:
	-	`sha256:822e618aa8fb78ebdddb1ff8a3de5f76eb73f7a8d958a06e1a159bdc14827f05`  
		Last Modified: Fri, 04 Dec 2026 03:12:12 GMT  
		Size: 5.2 MB (5234122 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2bd5f38b01c7ed7fe8439462dd7550a6a047ea1f0048fe0e69e1581b98b84845`  
		Last Modified: Fri, 04 Dec 2026 03:12:12 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:194d060e75007ec861820d26b0f917662fdb0b96a7fc3f39f46827138f45b044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.0 MB (156952418 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebbdb745501bc21eff9dbacbc32d24439e7451ad9eb3f791b693aa54992b065f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:46 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:46 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:46 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:46 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:46 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cf58ce0f2cfc01dc67e238a58d059b5aa454d2b6b6641adf10d938b4fd2157`  
		Last Modified: Fri, 04 Dec 2026 03:12:07 GMT  
		Size: 103.5 MB (103503049 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:096d8a5ac7f1fcfe7929a99639b2f8762cad3c7c449e712fe446f62f8f017a8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5242453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30c27cb2c370b489fb9bde8f3fff92a251f96c0cb4a2836e2123c596ce9f8bfd`

```dockerfile
```

-	Layers:
	-	`sha256:604bd6d1ce04ff7c1c372d0e1a10b3c34baffc8e5f975b3b0e1159dbfe56a714`  
		Last Modified: Fri, 04 Dec 2026 03:12:04 GMT  
		Size: 5.2 MB (5232937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b464b6e04a6cc2647335c6508506fc8c7a19654c5c6bc043dfa92c674ce99aa`  
		Last Modified: Fri, 04 Dec 2026 03:12:04 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
