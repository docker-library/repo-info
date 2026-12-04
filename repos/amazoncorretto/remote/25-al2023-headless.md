## `amazoncorretto:25-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:e4eb2ef3b9b7ba72131baa51a289691057462040f1db2030e325dd62a091985c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:de8e1b0e706da7b0c2504bab19fab5573ebc813af7ab169cada6bcaa01c0ff3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.4 MB (158412250 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01d87ef4b591fb0f763ea8172edf2b893b1feb98ec9bce52ff53323f4bd9e8b6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:48 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:48 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:48 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:48 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:48 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d82dffd86ba5726793dda050ab9b4bd33310959ca917eb923ae57c1ff59e7005`  
		Last Modified: Fri, 04 Dec 2026 03:12:08 GMT  
		Size: 103.8 MB (103846416 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b700a3130886c1b5d16e5f0ea336d2ca06b29943a0ee8c2c9111f57185a7067a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5217950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4eba34c274f96bb350bf0454e49583316418a9193dedc870a27f77f53203c440`

```dockerfile
```

-	Layers:
	-	`sha256:e21a58c37da8639d6b62a90e46456361d104bee54c43ebf576b1da0c056ca524`  
		Last Modified: Fri, 04 Dec 2026 03:12:06 GMT  
		Size: 5.2 MB (5208695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e97f2b147d8312bf2558719743d7cf5c4828ab21875772fbab3a5c1379bb1a0e`  
		Last Modified: Fri, 04 Dec 2026 03:12:06 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b522ea93042893c8c3657cca83e6e591f6531187d63f737b0f3fc42c984c9fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.2 MB (156204922 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c81ea2c7d69e66eb891ae92048ec9500b1d1fc9e20962eac93feef261f764ea2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:37 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:37 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:37 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:37 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:37 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b071f37c3fdec6d09740719b2cfd56bf7dd3153045c1e9b7eb8b9e512b2718f`  
		Last Modified: Fri, 04 Dec 2026 03:11:58 GMT  
		Size: 102.8 MB (102755553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:23fe04c4848368c278313a2731c9a1b9c19cb02aa359f03cc7e0f735b66f0838
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5216854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d394220a989e33e4f30d049a4d3bdfcfb07fceda122cb8f91da6778cf7e665f`

```dockerfile
```

-	Layers:
	-	`sha256:75d39d7fb7567ca42a69f9c000ceab24accf18aa19d87e489182edaed5c0dec4`  
		Last Modified: Fri, 04 Dec 2026 03:11:55 GMT  
		Size: 5.2 MB (5207507 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c47ed9d0a1429f84adce32d12db0dc9760f87a142b649dd2342f825b68984c83`  
		Last Modified: Fri, 04 Dec 2026 03:11:55 GMT  
		Size: 9.3 KB (9347 bytes)  
		MIME: application/vnd.in-toto+json
