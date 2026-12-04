## `amazoncorretto:11-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:dc5f50a7dc21f3dada04e4f4cb366fb68d629360f937d603da8b13a4bf287dcd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:f1c50e6940d9abaa5eb9acb3e40109c0435d8eea17bc75f3d6020e5bc36ec872
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.7 MB (130656686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:452f5897bf902620bd5a8f36ff7980d260ab2ee7964bbb3bc2d4f7bce8e06e5b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:26 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:26 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:26 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:26 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9db183cd48e6486093bbaf2a697ba9618039d87e9398b021a3de8d26d1d736b`  
		Last Modified: Fri, 04 Dec 2026 03:09:43 GMT  
		Size: 76.1 MB (76090852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a89f2b127830eb55c955658848716be7c02da48c627a8dc48aab5a78befee161
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5219399 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f63ab5621cd9f70cf3e7ace37d9ea0941b1de92f096586ef59509f38f13449e3`

```dockerfile
```

-	Layers:
	-	`sha256:d5f44c549a2d13d759d6006f637b516810ca78f1a20d814bc05fb2017e673a0f`  
		Last Modified: Fri, 04 Dec 2026 03:09:41 GMT  
		Size: 5.2 MB (5210236 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb03a8a2c019ea93c198f2a9389ff8a7a9923a021d41a041762963e3ecdfa9ec`  
		Last Modified: Fri, 04 Dec 2026 03:09:41 GMT  
		Size: 9.2 KB (9163 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b6bb3146f2b237d975701c386199bc4267c1dd4de402e16a46a4e1bd85415f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.8 MB (128795697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:794d6a38120474964ec7e875a94821ba2e6fc4228ed13989f249159cd487e93e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:53 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:53 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:53 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:53 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e43a19a41dbfe98d6dc8359e810100bd41293298e41c56c8eaa5697f388e287`  
		Last Modified: Fri, 04 Dec 2026 03:10:10 GMT  
		Size: 75.3 MB (75346328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5c7ce8c45765e2e0e41f00ba2a84851ce767a3fbf61096a3c8afaf6421f70a5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5219121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea3285e1f653d8a804715718f9ed31d031884a2a6f7019db5d5e319dfde58757`

```dockerfile
```

-	Layers:
	-	`sha256:091f4f5e19c5347c3e6e175e32fdb532ff1f63d2027169c72f5dce84c706fa2c`  
		Last Modified: Fri, 04 Dec 2026 03:10:08 GMT  
		Size: 5.2 MB (5209866 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:82cc6e74bea45dba0a0ad66e831231d6f004ae3ce7244c6fb308478cbb091c5d`  
		Last Modified: Fri, 04 Dec 2026 03:10:08 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json
