## `amazoncorretto:11-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:91d105783dafb191f4ae5860401963b1011c3fab6d19a60032528394b8a934d9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:b4898778f2881894827922f5a96374c78035c82e5af8d9a7d9594286443f0814
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.8 MB (120755498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88562f5e26d9218969e19a89d5e1aea3006e045b4a495e70566c382bf8e87569`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:43 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:43 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:37 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:37 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:37 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:37 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:68919e20c69c94f869c1fda3630cd21758dec14176dd344ef1d5a67fd50b8627`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 45.8 MB (45760057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fbc645881dd8c0ce8bb8631c51135e649e9b593749128a7ad698774723e6b97`  
		Last Modified: Thu, 17 Dec 2026 22:11:18 GMT  
		Size: 75.0 MB (74995441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:61b49ec79fdac48c5f6726e178dbf7bbca4db281d6315df19b63a706172a8f57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2985847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d15d8ddc666491c91449134c33ab8fc22863d1f67914040f356d6b85b4a234cb`

```dockerfile
```

-	Layers:
	-	`sha256:04196bbdf7777525b6aa35bbe9c8f187bf2045c08d2d254c2028e282bf09c5fc`  
		Last Modified: Thu, 17 Dec 2026 22:11:16 GMT  
		Size: 3.0 MB (2976990 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd70d271d0e9efae0eb5fd198a15e8ae9ce62c6b9f72c26d68b922db7d18bc93`  
		Last Modified: Thu, 17 Dec 2026 22:11:16 GMT  
		Size: 8.9 KB (8857 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:e0379d9c0fc4b0b1daa0788db88332be7e0f897b75cc9be8e676fe7f4e01f3bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116471297 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebd0ddb0f66c43847deee4baef9a3819a045b68359b22783ff8602bebe5a8d32`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:42 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:26 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:26 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:26 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:26 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:b7a18cb321c0448e205c261cc482fc72438008c533492a02da52c4be08f13418`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 42.8 MB (42750477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59c1c96bce2e202a279a9c84099acad8512860854f6b0346d7bd237b15f40115`  
		Last Modified: Thu, 17 Dec 2026 22:11:06 GMT  
		Size: 73.7 MB (73720820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d4db97da2e063f810d41540b67d43e60aeb8dbfe96df9ebc481f4eecfbf985f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2986080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c242d33f46463b1987d2bdebf08721298b35602fdfdd7b0471921800e802e06a`

```dockerfile
```

-	Layers:
	-	`sha256:08e124609da06ca500ad24b13453671cc3240b39d723f9c4227c6a8d0cda60c8`  
		Last Modified: Thu, 17 Dec 2026 22:11:04 GMT  
		Size: 3.0 MB (2977143 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e801711cb5e7e44938dde8eb81e88a2f6dd606b508ab3881ecd8e0307fc051bb`  
		Last Modified: Thu, 17 Dec 2026 22:11:04 GMT  
		Size: 8.9 KB (8937 bytes)  
		MIME: application/vnd.in-toto+json
