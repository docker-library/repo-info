## `amazoncorretto:11-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:140c8861944d7ae37d77684e5c866e3396cf336378ee0588992b10f28291a853
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:aafad2d405b4be9e9b40d76b25090e79cb4c23e412fd7a927ce35adeb9af206e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.8 MB (122822536 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38e5960e9820f93095bf9cc1ea0acf778c4a694cd692334fb5b6178c6a831cff`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:57:29 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:57:29 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:21 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:10:21 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:10:21 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:21 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db87a770eb7a47de8b9fab9cdc142c20e3d75889500c38581bdfc05c875feb5`  
		Last Modified: Fri, 04 Dec 2026 01:10:38 GMT  
		Size: 77.2 MB (77178189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:bdcbe9de3f55b16b01f8dcf05f9c8f3ec0ab6cde16afeadd0c60738b5e69c00e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3174032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bce42f8b40abadf4c15c78fecad5ae3149e3a92f8166e7eda9a2c5fe6dcd7e66`

```dockerfile
```

-	Layers:
	-	`sha256:f21e1b1a45701b5d71f1260a1fbf6eab528fa4b9637bc2678413997ee7b579b0`  
		Last Modified: Fri, 04 Dec 2026 01:10:36 GMT  
		Size: 3.2 MB (3165047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2cc9d0c5b73ac82c55705d4b073bb39ccea09f495e9cde42732d25fa5505037`  
		Last Modified: Fri, 04 Dec 2026 01:10:35 GMT  
		Size: 9.0 KB (8985 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:34fbf89718875a230d280f57aaea488e9138fa94173db0784242566e71d44365
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.5 MB (118517338 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2787b6af2caf60d47774a606f37507626c62b30af6cad5af23ef0f4422d62cea`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:20 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:20 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:50 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:09:50 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:09:50 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:09:50 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d61dd629faf49d6a4a3d139aa0a560a9109c9aefed9dce578b673faa2aeac8`  
		Last Modified: Fri, 04 Dec 2026 01:10:06 GMT  
		Size: 75.9 MB (75871131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9aefbffafb7b548b579569bff6f806b1c9eff50c7307c5093f7bc6348e5df043
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3174268 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f300824da9cdfe6ded0064491188fcce6e780b1ba2a3e6b83290b0965e3a1ca7`

```dockerfile
```

-	Layers:
	-	`sha256:4607346eda1cb7054c9f5d10ae8175a872ca48fe347ec55f6492f7a0dee433f2`  
		Last Modified: Fri, 04 Dec 2026 01:10:05 GMT  
		Size: 3.2 MB (3165203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:075c42984330ca76d891ec1bed8bf7b0cc1dc2f2492ee19f0502dabc16d3f300`  
		Last Modified: Fri, 04 Dec 2026 01:10:04 GMT  
		Size: 9.1 KB (9065 bytes)  
		MIME: application/vnd.in-toto+json
