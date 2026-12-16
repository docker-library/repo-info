## `amazoncorretto:25-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:4e9a1a39faa1875f75f7b46e95fd710b4cd1a5b2984d86af7d98c5ca36659439
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:707efc5d5031cfd2e758f7cb0f5911cd37c402309af22ff1d3fe20e42d2352c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.7 MB (150724531 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f45bb4893d585641b0febcde27ab0f792ab899c662a1406300d7aa63b45517f8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:01 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:24:01 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:24:01 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:01 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:01 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2b953f6ed43863de5fc2743f59f2d756a4e9d01eef0216aaefb29c1598c339`  
		Last Modified: Wed, 16 Dec 2026 03:24:47 GMT  
		Size: 105.0 MB (104959666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:bc0ab3353ba89fb4c2c6dd358e02e94cdd80c08a191dbcd45fb4bdc3aef42415
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3204398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:256641751fa8ea9d4343a107d42f544a599a31695f15bc6fa3cbe6713a0125e6`

```dockerfile
```

-	Layers:
	-	`sha256:3e71b72952dcfb03ff6319ffe87b5ae19be7e74661223c01f58516ef3da3e064`  
		Last Modified: Wed, 16 Dec 2026 03:24:45 GMT  
		Size: 3.2 MB (3195274 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3227245c6537ca777b82be5d802eb9e8932f7a1f4c5e9f102fc810e6eaf2b7db`  
		Last Modified: Wed, 16 Dec 2026 03:24:44 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:2c3c4067b0c8a0c659637a4a73a9b888028f6d4ce7f2df67d25e6efe0f5fd46f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.0 MB (145975530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e277fa75b3f65ab3a9a6c647f91a20ce719fbb8a3bdc069eb06ea5c1daefc3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:53:35 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:53:35 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:53:35 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:53:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:53:35 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:53:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7370503c39e05d067b43952721a0e401ff416768e1d7f16c551d5cea74cabcdc`  
		Last Modified: Wed, 16 Dec 2026 03:54:21 GMT  
		Size: 103.2 MB (103229026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7420dfe428209965e4b22b746bb9089595c6e62b8d7f85593ef8dcbd2c27edd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3203816 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b94165652aa05b83b47644981ac1e073686f24e184e1d4ca918f0ad83e6eafef`

```dockerfile
```

-	Layers:
	-	`sha256:e981bf6cd2c4585003b6a61c34fc60129006983a775def5abadc5f225b675208`  
		Last Modified: Wed, 16 Dec 2026 03:54:18 GMT  
		Size: 3.2 MB (3194612 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef0245083dbe749173044dfbf647ea54cddae3c90e0646fabdee709b10e457d8`  
		Last Modified: Wed, 16 Dec 2026 03:54:18 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
