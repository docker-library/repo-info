## `amazoncorretto:21-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:9aa4abc8423e34224155455f829def3fe783d5ec82ead9415042110fb035f30d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:c402071daada3ca224d99cd99bfd9522e0da79180877fec5407c42feaaac114e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.4 MB (136389974 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e18c3488869d90b8ba25c175e867301508469d634e08c188f1527f037cd5fa3a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:43 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:43 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:39 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:39 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:39 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:39 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:39 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:68919e20c69c94f869c1fda3630cd21758dec14176dd344ef1d5a67fd50b8627`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 45.8 MB (45760057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2655479d3f780fca0028c6b0d18421b5e9a9fd681bc48c2c6c3b32fd79f3ead6`  
		Last Modified: Thu, 17 Dec 2026 22:13:18 GMT  
		Size: 90.6 MB (90629917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:77e98332abab795a14d90545446c08b0c9c4286128fca41c796320192e5c4e5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3186036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:805f8ac2da551ecc097a87bf3b79f9121f31fe1d6d0080610c5928964f49c55b`

```dockerfile
```

-	Layers:
	-	`sha256:4374d3b43ade67ffb8c8e232415021b32bcac9599ec33c3abd341bb15e2138c6`  
		Last Modified: Thu, 17 Dec 2026 22:13:15 GMT  
		Size: 3.2 MB (3176909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cf232ffeaf88c6affd794b597946c7692c5592e4535e837ddde771a5487a7dc7`  
		Last Modified: Thu, 17 Dec 2026 22:13:15 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:eed4ca3f7d3efdf3af32854d70e494cef28728ca6d53032ad07484937a7339da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.9 MB (131920478 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9c2e8c8583d422430bf914d7480f2cb3c1bbeb8971a7f6c6c1535ccce857a93`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:42 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:41 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:41 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:41 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:41 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:41 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:b7a18cb321c0448e205c261cc482fc72438008c533492a02da52c4be08f13418`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 42.8 MB (42750477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d518826a0c012e941de8a7993231ce3c520f40a0ac59ce04648dd81e1c3319`  
		Last Modified: Thu, 17 Dec 2026 22:13:26 GMT  
		Size: 89.2 MB (89170001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:903cdfa174edba02be770c868f2f6d9e85da0d8d855be2c746f3f8285c77f3d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3185445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3291a8146094986f4cf70a384fd4a1f26c8aad234d3b2fcd8442f221111b8bc1`

```dockerfile
```

-	Layers:
	-	`sha256:9b29305fc5ab23e49d30df00a580de57d7cc0a87615f9b961c9e02ca00e5d94e`  
		Last Modified: Thu, 17 Dec 2026 22:13:24 GMT  
		Size: 3.2 MB (3176238 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00df3af58abfb4330bd1865f540976d1057bc1dab282fc702935da9d13213b4b`  
		Last Modified: Thu, 17 Dec 2026 22:13:24 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
