## `amazoncorretto:27-jdk`

```console
$ docker pull amazoncorretto@sha256:4f35061303825b9e3f191d84ed24cde7420ca84a718cb4260bbef4d65988a487
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5c4fadd2082a5444106afa0bd71c17c2f4f352f5546c3edeb237afb53adf808d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **246.7 MB (246672963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5583a534fd976d1545fbb7aa8f833dd2419de51478af86e0ba2a3399292c3d61`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:58 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:13:58 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:13:58 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:58 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:58 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:816c7f31803ce4101271be0e77fb56283bf4d6307a4699763b6296b7556eb9f4`  
		Last Modified: Thu, 17 Dec 2026 22:14:45 GMT  
		Size: 192.0 MB (192024779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:568de8cf2f45f83486241984040ed2b3ac3ca2329c20cd04282c902fbaa681b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5393727 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:359bcc6a26ebc3497a6e9a5e4ba2fb2265263697ccd922c64524bd26881c2a3a`

```dockerfile
```

-	Layers:
	-	`sha256:08de4943de77752de214a167dd8a3c98a7602bf70bd306126c423fdc8128f507`  
		Last Modified: Thu, 17 Dec 2026 22:14:41 GMT  
		Size: 5.4 MB (5383021 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09c2c6685f84dad7e002488819593d927421a3aed7ef79d144a6753c4e46b895`  
		Last Modified: Thu, 17 Dec 2026 22:14:41 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:2b54258cc97f46cbc6722f750d82120a75ad49ca245e1ba21e2ecb4a5812c8c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.7 MB (243702610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55d4ab54a9916c20991e183ca2d4bc9a6c0fdf1a5d74dd909a7bb8f4f2e6ac7c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:09 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:14:09 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:14:09 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:14:09 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:14:09 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:14:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c49e07b1b42d3da9eec33d0c4782f09f0cae186d0c0c4e6698ae8ec23b3e08ff`  
		Last Modified: Thu, 17 Dec 2026 22:14:59 GMT  
		Size: 190.2 MB (190191437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:190b2be9f70da128aa8093e0cf940be757c3810b81a5a1de27f1899ca2840f3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5392826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:999307022eb9d32aef199f4dbc63369e4570226861ad416d34da28543fbea376`

```dockerfile
```

-	Layers:
	-	`sha256:ff3dfffbe28a8624950fadab5678aa77898ff8f23191a894e88cff1d1cf1b08d`  
		Last Modified: Thu, 17 Dec 2026 22:14:55 GMT  
		Size: 5.4 MB (5381992 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a73c779c2515ef3461a7af60b2c68bab8daa6fa2b5cb6cc08ebbefc6c0f2ca2`  
		Last Modified: Thu, 17 Dec 2026 22:14:55 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
