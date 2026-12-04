## `amazoncorretto:8-jre`

```console
$ docker pull amazoncorretto@sha256:fa157b9a49c8004385b5c300f7613c26237393b551b254581dd257bc3dbd5fcc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:0f69c738af4fec6f63b2361b3003e5b4aa67045538b7a1e313601b2e828efc3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.3 MB (109307061 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:402de9bd89610e13b5122665d1c8cad164ec75c49348ef7169f5b47f2b2826d3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:08:57 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 03:08:57 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:08:57 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:08:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9499cf3f6a720e363e9e4d83487e7f57083c2266e3d62d591f25babd0c439d1b`  
		Last Modified: Fri, 04 Dec 2026 03:09:11 GMT  
		Size: 54.7 MB (54741227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:bb1b0e34ad6191e364fed56c32321cbed25f1221beefafeb86194aa0dee016c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5228064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40009302c89fb32b36d8de9b408d12799c8fa716b57a29aec8b4de9c412352fa`

```dockerfile
```

-	Layers:
	-	`sha256:a9e021ffdee10b6f73036a9b7ab737430fbc87b7e3666123b52249bc296f24a0`  
		Last Modified: Fri, 04 Dec 2026 03:09:10 GMT  
		Size: 5.2 MB (5218277 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f6975a592591f022831155201f6504d13dc7fed297028c43e9010c00092842fa`  
		Last Modified: Fri, 04 Dec 2026 03:09:09 GMT  
		Size: 9.8 KB (9787 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:9fbbc19dcbc07960d650c7920e3458bf3ccf86e8eb300dac400ea75af11b2674
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **107.9 MB (107928858 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdd4ec73860e1e9104f7efa12a3c2c9aa73e6da601cff8e067439292890a6530`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:17 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 03:09:17 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:17 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b44943004fdb7702fdaf412328ac8ac02ac244d9139c91fcfe6fc16a154d3991`  
		Last Modified: Fri, 04 Dec 2026 03:09:32 GMT  
		Size: 54.5 MB (54479489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:fe6a673e0e55468388fd05dbf2a50aa61816e5206773e95e8f5b805eebb249cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5227849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0ce56d702c04988e163e13a1d738b1a01cd52f3f8751be619e7cbb06688214e`

```dockerfile
```

-	Layers:
	-	`sha256:217bfb54da229886e925ad730348547985baefee426496451aed8184ed0b41fc`  
		Last Modified: Fri, 04 Dec 2026 03:09:30 GMT  
		Size: 5.2 MB (5217970 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eeb6cd3fc09d54e8446dc7d55bd2d4d99746d1e7ddae79f1f0f35aa6f7402698`  
		Last Modified: Fri, 04 Dec 2026 03:09:30 GMT  
		Size: 9.9 KB (9879 bytes)  
		MIME: application/vnd.in-toto+json
