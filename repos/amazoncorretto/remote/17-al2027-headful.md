## `amazoncorretto:17-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:2b9f54e81ff07b045881f932487ef7f891a70e45cda6c355cfb058d67784bcb4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:347d9936a93fd7b81444d0e1226fbfcc6a09aa243643780198452c1a2cbfdf13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.4 MB (129441027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e012b4a877558b046bb44517ac470a349f161a928b1006458982f2f47992908`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:59 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:59 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:03 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:03 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:03 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:03 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:03 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:03 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:8b3ed307b79e0a05c0a30ca04bbdbc820d48adacea830f2f594b5e487af2d0e8`  
		Last Modified: Tue, 08 Dec 2026 13:16:01 GMT  
		Size: 45.8 MB (45767043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab4cf2d54075adf21b4c54dbd62d9f2003f2c5fd90c3a27d7441320381e2e771`  
		Last Modified: Wed, 09 Dec 2026 22:11:20 GMT  
		Size: 83.7 MB (83673984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:160ed87ffd3be5279df7e65a0dbc5aa20d883439ea9ba5ec25cdc267a439cf39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3161698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bb3c43f4b2f22bee80717844a41035beac432c549d3f5403d648d08deaa5d81`

```dockerfile
```

-	Layers:
	-	`sha256:b61dd291cddd9e60d0ad4bf59dbce3580441b6218c3308837e1ca26df023f4c2`  
		Last Modified: Wed, 09 Dec 2026 22:11:18 GMT  
		Size: 3.2 MB (3152571 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f8a63498bf55753d76764a51ef5771157e8144c52759f31f61c9e5cb1a901fdd`  
		Last Modified: Wed, 09 Dec 2026 22:11:17 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:baf3633ecd8dd14e3c497cde0f59f34ad0f48b565e8a41aa5c0b8041188ac0a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.3 MB (125331380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f817ac3f762a20257a254d931492be13d0d4d4afd249450647ed345a45c1fb6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:56 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:43 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:43 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:10:43 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:10:43 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:43 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:747cd9aefb981b3d41820377b44fc0d61a953ac40f474ecc13482a4fc22e8102`  
		Last Modified: Wed, 09 Dec 2026 21:49:08 GMT  
		Size: 42.8 MB (42763068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b1245d497e6a3a5a6e77a39b413fa12b5e1a3acfdf6c5d5af104fe59d9c7e8c`  
		Last Modified: Wed, 09 Dec 2026 22:10:59 GMT  
		Size: 82.6 MB (82568312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:397fbbb01c6f9ef57cedf241c11981376c52381e4ca080f60d6c719e44ffbf14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3161105 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ac3d88ce97f7ad248a5e2d517d656c0459c20bbbf61221887bcf0d555616ce`

```dockerfile
```

-	Layers:
	-	`sha256:7e8f90c086dc11ecca53aa46f6d7a1354338f9ecb54df159bd8ee10d49c79c7b`  
		Last Modified: Wed, 09 Dec 2026 22:10:58 GMT  
		Size: 3.2 MB (3151898 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44b10b3f72a318a2a401ea47590aed7ff642668f6b18718f292c1b1df8f2b876`  
		Last Modified: Wed, 09 Dec 2026 22:10:57 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
