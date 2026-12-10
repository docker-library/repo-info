## `amazoncorretto:27-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:6d56266d15847b821749e2f2ead38348020cd6e6d1d92553b0b551b66740e267
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:a5d14b168fefb73a6edd5148e0db23fc94beefdc49b810ab2de118343ca0c940
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.9 MB (151928947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99829f709681c0eaaeb1419f374ee5ddb15be3f5e0c5606124de1f9d93aed981`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:59 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:59 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:46 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:46 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:46 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:46 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:46 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:8b3ed307b79e0a05c0a30ca04bbdbc820d48adacea830f2f594b5e487af2d0e8`  
		Last Modified: Tue, 08 Dec 2026 13:16:01 GMT  
		Size: 45.8 MB (45767043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4729c8beffdab301a46d4bfd22ba2beef7a8d0700dae16cda99d81741464cfa3`  
		Last Modified: Wed, 09 Dec 2026 22:13:05 GMT  
		Size: 106.2 MB (106161904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:677008ff952da6a4a12738afb00116dc94bcf62e65974c68bc3d15bb12ae5703
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3169983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ce7178515921b3cb2db5112205716ef6ca242dd71cefa1cd64f148fad8f2ca5`

```dockerfile
```

-	Layers:
	-	`sha256:bd5594f843a7ea6adbf171f64a1a75f57cbe3993e5ec7d882b82494b6f0d3d42`  
		Last Modified: Wed, 09 Dec 2026 22:13:03 GMT  
		Size: 3.2 MB (3160859 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a627e0b531f22ccb3aa63247bfa05a2970a9f0b470d5bde55459ed1ce4bcdea`  
		Last Modified: Wed, 09 Dec 2026 22:13:02 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:2c776bc19cf85e4130d2de20a74cf4970985d6e75985345c84a8f9e623a66423
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.2 MB (147227076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:becdbef41346b873453eb5d6ddefa1bc5bb97b8bfc492671d36962be56b1ec68`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:56 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:35 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:35 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:35 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:35 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:35 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:747cd9aefb981b3d41820377b44fc0d61a953ac40f474ecc13482a4fc22e8102`  
		Last Modified: Wed, 09 Dec 2026 21:49:08 GMT  
		Size: 42.8 MB (42763068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac12889780bd284e887796f5aa1dcc16fe02b2fa82c783e807ef1e357cd24d66`  
		Last Modified: Wed, 09 Dec 2026 22:12:54 GMT  
		Size: 104.5 MB (104464008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:74ea262a6d29c4f9b076c84810fd1d71a2336fc22f2480b68f00417a8dc31288
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3169397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23934847bf63c80108f05ac3824d795fb4070f24b12f3e51aeb4aa15c926d8f0`

```dockerfile
```

-	Layers:
	-	`sha256:83d9695153df315f4a0a1aa1fb9618c897a349fb205d8f9f1a18d973ec371d11`  
		Last Modified: Wed, 09 Dec 2026 22:12:52 GMT  
		Size: 3.2 MB (3160193 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20a788607f082afa61e7e15dd40ac1d488b3d564745a2ec9f74053b1956ff440`  
		Last Modified: Wed, 09 Dec 2026 22:12:51 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
