## `amazoncorretto:27-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:deee8795467374b955aaf04e2c6478f26ca90f7e65951cf12f357bb416a044fd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5dc7ab403b31e683946d1cea3b6b1ac97e47600251483ad8c7e5983792c79854
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.9 MB (159888015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5331f4c05f585e249d730a0efae2561483dace0aea3b9dcb0f30806bfa8e79c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:54 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:13:54 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:13:54 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:54 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:54 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54326b4b6848e5d7b8a1571da26ad06a074e81f5b0c402c0b484e67c91eb2631`  
		Last Modified: Thu, 17 Dec 2026 22:14:36 GMT  
		Size: 105.2 MB (105239831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ac46a82caca2d93785e96938afad73ac1163317bf660d9c33505ef5067bcf66a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5258807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16870086b226c3536df5e7487732122ccfa48eba5ade8169b8e596be3e150b0f`

```dockerfile
```

-	Layers:
	-	`sha256:8396a9a6bfb7dc2324bd8338202a9a8012f53a1f81ab19abc45c3a307ada801e`  
		Last Modified: Thu, 17 Dec 2026 22:14:33 GMT  
		Size: 5.2 MB (5249552 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:98459423b5e15d00a9752fae1af20d4b3fc499acbccf85af4b79e37c4f6b335a`  
		Last Modified: Thu, 17 Dec 2026 22:14:33 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:09bb4a615135a115997069777babd2ef3002b9032020ae0f41ddc52ab3d3275b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.8 MB (157806207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe72a258b6b01a140a8d8b24ee60c66d03a952e124257340c8b6d6cc1f24fa9b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:08 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:14:08 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:14:08 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:14:08 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:14:08 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:14:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a24e9269e1f80bbe292c657f555b8b365d3afc9c3e81bf957b9bd5cabfb2f5`  
		Last Modified: Thu, 17 Dec 2026 22:14:51 GMT  
		Size: 104.3 MB (104295034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e5c8bf94b6d5ebb7988278bf9b0d20bd9b6a149151c7163470cfdd9060b1353e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5257706 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3d7e571c828beb617e1559e616ddd6101b6a75040c08d2f49fd06cdb4f47ea1`

```dockerfile
```

-	Layers:
	-	`sha256:9610d936e906f9a6230b72cd479580677be7607e78eac699978307c354e0644e`  
		Last Modified: Thu, 17 Dec 2026 22:14:49 GMT  
		Size: 5.2 MB (5248360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ba9a74668efb0ee9dc4a0701f47028243956f00a5b7df727c01ea3413bb10ef`  
		Last Modified: Thu, 17 Dec 2026 22:14:48 GMT  
		Size: 9.3 KB (9346 bytes)  
		MIME: application/vnd.in-toto+json
