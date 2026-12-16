## `amazoncorretto:25-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:8fb21e887e21762bbdfbedd2c35902f918e07387499dd9a67a27463f2e3dae4c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:8d0a001f1208928b20391b953f080e40286a8da1eeed13abbca32ae2bba05e08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148531221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9c53fac70a5aad23486ba8229dca354fa868edd44205ca7877791a375adc48a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:23:55 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:23:55 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:23:55 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:23:55 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:23:55 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:23:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f60b97e675fe82dcd81f8d30a591c15942788a4d3ab89829279a1fc1a5a7878`  
		Last Modified: Wed, 16 Dec 2026 03:24:42 GMT  
		Size: 102.8 MB (102766356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5180a66ed8cded7d251488c77b7406c4454634c58d5a820ce4dcf61c5090d617
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2992830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e9427fbe3e258469ffa1d0e426c225e141c1f68b26204d7bd6bbe470ecf4753`

```dockerfile
```

-	Layers:
	-	`sha256:580790f609d0a5f9335e4beaf71838d21b4193b330e72f2dd0437896d79078d8`  
		Last Modified: Wed, 16 Dec 2026 03:24:39 GMT  
		Size: 3.0 MB (2983877 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16fdd41a40b8d100738a4c23f81ebbdaf901ceb025d62a2c492e5b477334856a`  
		Last Modified: Wed, 16 Dec 2026 03:24:39 GMT  
		Size: 9.0 KB (8953 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:04c7e94bfc69e5a57802cd35ef742ccc898c272bd359328bfd5c451d706f7bb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.8 MB (143810870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8f22d2fca33507798a135dd6a8d9d029ca6229898874dd3de4fd8c5e0de5205`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:53:36 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:53:36 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:53:36 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:53:36 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:53:36 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:53:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8822e5711583c495f91191059fb6965167fa0af89e77e308715d42485dc5012`  
		Last Modified: Wed, 16 Dec 2026 03:54:23 GMT  
		Size: 101.1 MB (101064366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:51031908cd033901695eafd86666d42f65f85217ea167de28bf464bf8b9beeec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2992245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c51463878ca9133959733b290977cbf69aa6b721eebe3e0da640c72920f578c`

```dockerfile
```

-	Layers:
	-	`sha256:30da8a11a0395b2e3a095043400c6936e7e6a4193b30be10cfd7e9941a3ff9a3`  
		Last Modified: Wed, 16 Dec 2026 03:54:21 GMT  
		Size: 3.0 MB (2983212 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a7f37c4c297e1db7cbb163042e835cbefad9da3154039e16f98250522c4c0d5`  
		Last Modified: Wed, 16 Dec 2026 03:54:20 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
