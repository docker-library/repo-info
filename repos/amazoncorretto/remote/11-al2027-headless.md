## `amazoncorretto:11-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:140b8b0ffd4adee24c7a588b20ac36b567c17bcd2d1084de0119d312d7c4d686
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5ebbd781e2d51bac8f1252ec25ff1419a5032f8932a1ca0e4dbfb2d51a836d72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.8 MB (120756123 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:810ac2c297ad5cd96c3a8b2988dda2aef17a57ca9bb5e1634ec483b9cacf03d0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:04 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:04 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:16 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:21:16 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:21:16 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:21:16 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:16 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:9888c9cbdd96cc6ce836d99dd5b116d61a59b19b9461c38d27c9aae862c6f804`  
		Last Modified: Sat, 26 Dec 2026 23:05:15 GMT  
		Size: 45.8 MB (45758768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c097a737bc5ab60ad22d9f4db1e73f6098c0c5d5dee1af4365f532650f66f1ec`  
		Last Modified: Sat, 26 Dec 2026 23:21:53 GMT  
		Size: 75.0 MB (74997355 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ebcd958ddf0bb5248c606c834e7957acd6218524cfc450fed70b54c69e697fe9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2986624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a37d54208cf8b2953fd93393d73dbcbab11a359af4a6b8fa4a25adba7982c2e1`

```dockerfile
```

-	Layers:
	-	`sha256:c31b019d60e10ddb9d05c5c2d4909238f28baf628a99abd609d702ee3a35d47e`  
		Last Modified: Sat, 26 Dec 2026 23:21:51 GMT  
		Size: 3.0 MB (2977767 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c30d22f3769bbaddabb633fe4abbfe4a82ac9ff2a56624dee212ae57eda0800`  
		Last Modified: Sat, 26 Dec 2026 23:21:51 GMT  
		Size: 8.9 KB (8857 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f16f387c7b3ccf96735b5005bc1b129dfc30828ed7ebec37ec3ffdd7c2257092
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116469747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81edd46dc8dd769654e21e505286e5e5fa8b86a92757aecd74eef8d002f39cbc`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:43 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:27:43 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:27:43 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:27:43 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:f7f2a8e07b6405bd2c2f71ae4672bc0e3b3838cb1f1f3b330eca4d53568d7acd`  
		Last Modified: Sat, 26 Dec 2026 23:07:23 GMT  
		Size: 42.7 MB (42749530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2364acfb476f8be964da3572d72c987f0376ae145342934e4fd632d52d38856`  
		Last Modified: Sat, 26 Dec 2026 23:28:23 GMT  
		Size: 73.7 MB (73720217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9d3e78745e5f48922aecf130d4a632c8838214de8e3f744b2333444c797ce0ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2986857 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b057d8d816ec07d11e959036732eec845bb078673133416c0b639cb0a1859c42`

```dockerfile
```

-	Layers:
	-	`sha256:7420169fcf5602c92c76da79e80dc0ef3fd29084094b2f6a6f92c85b87b59e7d`  
		Last Modified: Sat, 26 Dec 2026 23:28:22 GMT  
		Size: 3.0 MB (2977920 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ced5d9b1b45f685f08e4c5bfddaaf3ed752eb09cec4e569cc3cf930fa7731708`  
		Last Modified: Sat, 26 Dec 2026 23:28:22 GMT  
		Size: 8.9 KB (8937 bytes)  
		MIME: application/vnd.in-toto+json
