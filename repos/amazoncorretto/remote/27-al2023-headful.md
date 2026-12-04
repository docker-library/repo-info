## `amazoncorretto:27-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:4801e406f65736ca433c486b2b8c877caef8216abd0dda90ab4bf358b3e11ad7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:c86ae086d3d47f6402d18f60444ec4615076ff06af43ae8bdea4b18d2d3600cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.5 MB (160528759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc2788081468861f61697f84335311b52fa242d853c726c7c596eaaa863a0289`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:35 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 01:12:35 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 01:12:35 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:35 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:35 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11465beb0d85e55022f44037d8451012b3a8cbd0aef16e6d8f84b7bbe32c2d9a`  
		Last Modified: Fri, 04 Dec 2026 01:12:56 GMT  
		Size: 106.0 MB (105962925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:61c3b3e310ff51f64e57895adb7e17840f5b71756e363a95376963e9cc5ac5ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5240267 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f288b011d6302e2af51bca918ed1e78924af6fe51d683e25a5fc95abb0ffdb99`

```dockerfile
```

-	Layers:
	-	`sha256:f5c98fb9b419add5cc9a599d086988b3032c096c21c50941cf61f4ad42304420`  
		Last Modified: Fri, 04 Dec 2026 01:12:54 GMT  
		Size: 5.2 MB (5230845 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7fbc1bbec051cb8276855b84bb9b32237fdaa242659cf5eb2cd892ce42ac0244`  
		Last Modified: Fri, 04 Dec 2026 01:12:53 GMT  
		Size: 9.4 KB (9422 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:6584f2337d7438b79027887f57d8fece3ced291da8acc8bbc50e068158617f66
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158484763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77c6f875978f85b540b0865c3b5d42ecc5feb40a6185ff117c01ac5f4397027f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:21 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 01:12:21 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 01:12:21 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:21 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:21 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c705b14847aa2d74154428f6c69c3be2dc1560b6f7df4f13713e1395c867226b`  
		Last Modified: Fri, 04 Dec 2026 01:12:42 GMT  
		Size: 105.0 MB (105035394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:39661c7bb99387106c97602963e4f90a65b2b95560b870622ea571371957e09d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5239172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73f03aefa3ab8f7cfdef73511d733c2b244e0db4c7b9a7b953488490f8f575a3`

```dockerfile
```

-	Layers:
	-	`sha256:54117aa31df994a96ac6ef65d0d58eb217b9a5e95a7989d5b07dbd7ad1feb1c8`  
		Last Modified: Fri, 04 Dec 2026 01:12:40 GMT  
		Size: 5.2 MB (5229656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cc9acb83eadbd44fa3c3f9eeab0a98160158988487cf134510ae5664a9e2bb7`  
		Last Modified: Fri, 04 Dec 2026 01:12:40 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
