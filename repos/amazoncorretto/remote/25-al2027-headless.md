## `amazoncorretto:25-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:1aca4b4a35cccb338255cb9cb15051b1f86a783ffd889e329c426723f4a3bc6a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cfd27a198e8103b4cd05a1b13ac0173996e13fcb5de3d873cc9e825a14afff6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148528738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a26c81cdb8fab4a3808e59b3dc964d84fc8524efe1365579152e29107e085f0f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:59 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:59 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:14 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:14 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:14 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:14 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:14 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:8b3ed307b79e0a05c0a30ca04bbdbc820d48adacea830f2f594b5e487af2d0e8`  
		Last Modified: Tue, 08 Dec 2026 13:16:01 GMT  
		Size: 45.8 MB (45767043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30fa0122364c91ed7b2ec3954f19bd6534c5bfbbecb3559d2aed0b9dfcc6d8e9`  
		Last Modified: Wed, 09 Dec 2026 22:12:33 GMT  
		Size: 102.8 MB (102761695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5f0b7df87de45316aa097e94d6b76808d2d356e5e328073bcbc3e5a641c7c369
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2967076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db6d051045b977e72ea8ba2442a7106fc9c464998d057f74ea500e0f7802e24a`

```dockerfile
```

-	Layers:
	-	`sha256:76b57c5a3f4bca74dd1281d6bea199d7734d2154434168d623d6934dff455a3d`  
		Last Modified: Wed, 09 Dec 2026 22:12:30 GMT  
		Size: 3.0 MB (2958124 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b70e3aedbab8cf60d4306cb42644597930cdbdd10f278026a01c87f61e18623`  
		Last Modified: Wed, 09 Dec 2026 22:12:30 GMT  
		Size: 9.0 KB (8952 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:76231c3097ab20e0460b921e8bf7857bd4e8fb1b4d2e9d32fd2f1ea1861522ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.8 MB (143828272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0791e48ee91beb6ac120ea305ee4681e4020109f52a3bb074e715170073934a1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:56 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:58 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:11:58 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:11:58 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:58 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:58 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:747cd9aefb981b3d41820377b44fc0d61a953ac40f474ecc13482a4fc22e8102`  
		Last Modified: Wed, 09 Dec 2026 21:49:08 GMT  
		Size: 42.8 MB (42763068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:324953941da2edb6d8e7036c77a1de8e04d5307fc2798ab8aaa6c76252379864`  
		Last Modified: Wed, 09 Dec 2026 22:12:17 GMT  
		Size: 101.1 MB (101065204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2c6185be9dfce2d1da16d8746ca730cd4844fce9999d495e2ff29a4d21750fdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2966492 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fee1bd2e8ebfdddee35bf938d28ced951428df494e336013bc939f90e124ba9a`

```dockerfile
```

-	Layers:
	-	`sha256:bf03fe848f16abad19a8d8bba55d73be8334ed07e1a6b58b68713fc631d890a4`  
		Last Modified: Wed, 09 Dec 2026 22:12:14 GMT  
		Size: 3.0 MB (2957459 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d106f52997bc475572e856abcb35ddf4349122b45e4a71e92779d320e9f86ca`  
		Last Modified: Wed, 09 Dec 2026 22:12:14 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
