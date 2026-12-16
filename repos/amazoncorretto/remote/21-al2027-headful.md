## `amazoncorretto:21-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:df945a8b11fc64352975859a37858f7486c473056d56c292f534bfe70ab0abff
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:4bd937c279d93669a2e6f05dc71e5ae81f19996d3992ba13260a8234096fa54b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.4 MB (136395423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:876006b87198508b4d593e1c538919e7528ef85760504db63a1adc53102d33e0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:22:58 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:22:58 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:22:58 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:22:58 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:22:58 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:22:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fea4bd2e86d283cebd06f32b558501c8433f552f0fa3a705f3e4ccf27e18aa30`  
		Last Modified: Wed, 16 Dec 2026 03:23:40 GMT  
		Size: 90.6 MB (90630558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e18583eeb1481aff90139b693192fd854d05c35882c903b81a5b79573bf1cc3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3194464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b37e08d993081d22b0e062950e8b08b59333b4b3adc20377acb2eef4f05f467`

```dockerfile
```

-	Layers:
	-	`sha256:3bea3854d6fb9e3213f8807528a982fedfa8e7f8391d998e559916422c5d60b9`  
		Last Modified: Wed, 16 Dec 2026 03:23:37 GMT  
		Size: 3.2 MB (3185337 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c529e495e2ba502b0a8ccaffa114077c0a85e89cd93b6043237c18a909b62823`  
		Last Modified: Wed, 16 Dec 2026 03:23:37 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:1eb99e885efb3215b7f1a33b5b556c602326ed2b00d706311d9bae9e97da5db8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.9 MB (131914164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:389a0f98c246260fc5b49f97934311e9e98ff1bf19b54ccd3dfda2b36a2e3aaf`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:52:39 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:52:39 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:52:39 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:52:39 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:52:39 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:52:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3689243ad0d1f3ce0274857ddd282964e68a7fb9f34c6daaba8d7e5551afa125`  
		Last Modified: Wed, 16 Dec 2026 03:53:30 GMT  
		Size: 89.2 MB (89167660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:218ba3fe5cb034105382925f4459068463bbf6add52080932164adb1e9840ce9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3193871 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbef3794f0104e82b0ac8f52eb92ab5add55a2f4740a416d96f1592bb0211373`

```dockerfile
```

-	Layers:
	-	`sha256:c23e10ba8ec87db78b47bc926d5d416587626a91b4d9882c82e35a7d8c4a246b`  
		Last Modified: Wed, 16 Dec 2026 03:53:28 GMT  
		Size: 3.2 MB (3184666 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e92d5f7fabf9870af7f6036489ddd294ba03dea5db10353d26c0eb6b1c7ae2aa`  
		Last Modified: Wed, 16 Dec 2026 03:53:27 GMT  
		Size: 9.2 KB (9205 bytes)  
		MIME: application/vnd.in-toto+json
