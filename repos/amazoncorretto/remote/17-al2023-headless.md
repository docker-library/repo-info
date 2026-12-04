## `amazoncorretto:17-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:e1d32e5c18e0ec993d575e716e3b001c91f38ef61f5aa02546a3459176d9737a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:110e44d47740cf140aa9b515a91cc93e98070bf5ed60e5c0d27eef24abe48a68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.2 MB (137167273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:532e9ae2f1e7a76331681cb7722bf43d10d4911535b7535a5114cf5e6c7a13e8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:24 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:24 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:24 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:24 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:24 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db4c9d27d2710ab3cd5a3ca730a48269b3ea23e84b88ff039b8644f9270434e5`  
		Last Modified: Fri, 04 Dec 2026 03:10:40 GMT  
		Size: 82.6 MB (82601439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0080b103fdd3d25da09237d00be9de90ec83c03cef5faf544814648214565c79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5206390 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22230c39ebcb43d4f2556986338a4970f6dd9a10f9ad56b7b41dc9f103e5110`

```dockerfile
```

-	Layers:
	-	`sha256:8d1a7d6bef45fd7fc6e4411191f55c686ab54f438d54a1c9959fdf679dbae8aa`  
		Last Modified: Fri, 04 Dec 2026 03:10:38 GMT  
		Size: 5.2 MB (5197128 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e90f21dd44f1b742e6e4c47d1ed4ecb35826b084f1f3488b91e0a9de933b84e6`  
		Last Modified: Fri, 04 Dec 2026 03:10:38 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:5d9e4e36dce10ec0731a6ba7104e8e149d812a8dc60f4f20d0bbc53bafba796b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.5 MB (135499472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3611bf7676e627d677ed7ef607bb6a7242501f0f021038da9c381a76a629e862`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:35 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:35 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:35 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:35 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:35 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b354da823250aaa8931903475e7d7f963112469b13d9f6a89fb3d8d47101ab8`  
		Last Modified: Fri, 04 Dec 2026 03:10:53 GMT  
		Size: 82.1 MB (82050103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c27682bc0969f3b13f66fe8d342b9611f4f3e7f32fcdb08be72863f40594a109
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5205283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e6b169f51084924202f6ad679f4174845b87fb468684d3b58230fbd47b92455`

```dockerfile
```

-	Layers:
	-	`sha256:330aafb6739ec0b445bf838b6a3ffc99bc93e0657a28279f88fc1a403213fc7f`  
		Last Modified: Fri, 04 Dec 2026 03:10:51 GMT  
		Size: 5.2 MB (5195929 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8adb535a7d31a23ab4c894580ae03bffeede0b0a5bfb14f90ba8f9a69531d656`  
		Last Modified: Fri, 04 Dec 2026 03:10:51 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
