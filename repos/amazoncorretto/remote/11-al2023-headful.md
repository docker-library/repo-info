## `amazoncorretto:11-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:061cc453719925da10feb86f6e1011360816eb86e2f35cb30c6b88c39031e04c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:272baaf302ac14a69a7a82be6aeffed02fc993b9fb21884bcce7438f1877ff54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.4 MB (131358823 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da54d479fe6b9c8fb2671c742066a57f7e6ae6a77d38a7f2fd7cd3e0fd83e28a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:28 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:10:28 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:10:28 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:28 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5879875f95dd22d9418f2c6f67e9740e9057b7854be2f621d485fff5c791c589`  
		Last Modified: Fri, 04 Dec 2026 01:10:45 GMT  
		Size: 76.8 MB (76792989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:26f0e4b64e554c600155515b96e3c7b7e959831c6656ea4e8fb47f03ab2fa2d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5244946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5da7578108b16215e9a4a822acb2ce49e2789da025ca93464bd21d0eba4d200b`

```dockerfile
```

-	Layers:
	-	`sha256:38b9cbca829e7ef46d856bc6da4931dad1d2ffc1ac39e1ef95c5f22bc94db214`  
		Last Modified: Fri, 04 Dec 2026 01:10:43 GMT  
		Size: 5.2 MB (5235661 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:752d48e4ac8eae3064db5f2a916e896c161fcbd21f323471eddf1f215ad54c7c`  
		Last Modified: Fri, 04 Dec 2026 01:10:42 GMT  
		Size: 9.3 KB (9285 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:8174ea0814f54146c7d1ad2a9fb646701134dfbacb97a74291ab0b3b51ad5e8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.5 MB (129516404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4abb975e8f5a3d607f6a3eccacf8a4fef7ef9e41a6ab5c2399449fe8f2fce88`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:04 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:10:04 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:10:04 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:04 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5be2f14a06cee72dad23d210405ac3ceff7ee554d4c9a2724a0ba0a57f0af033`  
		Last Modified: Fri, 04 Dec 2026 01:10:21 GMT  
		Size: 76.1 MB (76067035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:312a63e62d05b37ec7274273039921933f96955468775a87ebff5a9587151464
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5244670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:837bdae60855aa7882fa585a8e8d20be6441e36b9a24553a377e62ccd4fb33df`

```dockerfile
```

-	Layers:
	-	`sha256:51ea6370973240794f09376c693ced231916978679dcb7ee8ecea1c8a25146b9`  
		Last Modified: Fri, 04 Dec 2026 01:10:19 GMT  
		Size: 5.2 MB (5235294 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8da48adef45c0d9aa64a9075f0def49e21007afb4e345f7c69ad3af5629ae707`  
		Last Modified: Fri, 04 Dec 2026 01:10:19 GMT  
		Size: 9.4 KB (9376 bytes)  
		MIME: application/vnd.in-toto+json
