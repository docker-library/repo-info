## `amazoncorretto:21-jdk`

```console
$ docker pull amazoncorretto@sha256:9eb1adc70aa8efe5c731b2ab4f0988c43e9ce3ff4de746518f169f1089aa7b63
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:3a0446676f7cb9c211b28141856df8210cc67ec678d8aad5f1247fe1161b4864
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.4 MB (225364282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb3e1277c4396b3c4172f08105f872240e25c41d80a5b6843a874a443214bc09`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:50 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:50 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:50 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:50 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:50 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a313c53e0245b6058e7a1febf741d1beae5093a83cb9f0edac87ef9bfb640c2`  
		Last Modified: Wed, 09 Dec 2026 22:12:11 GMT  
		Size: 170.7 MB (170740738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e0ba3449973d4d508df33dc063160b8dc3b3919fa7c27a3c2c6ea39860e5638f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5342729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1145c48896cb7fe158b93098ace75a1a33e34c8f0c05ccb76d3f6860fd90b634`

```dockerfile
```

-	Layers:
	-	`sha256:e093d3648aee47009818872fd45aedb64f402467451566778de41108fd6cef12`  
		Last Modified: Wed, 09 Dec 2026 22:12:07 GMT  
		Size: 5.3 MB (5332013 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:390add8fdb9578ca01c799f90ca1599947e7c1e65eaecd7bd040fece42dd34ac`  
		Last Modified: Wed, 09 Dec 2026 22:12:07 GMT  
		Size: 10.7 KB (10716 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a8caba2168e54c0c81cfe19a7d23e2d8d132045636b9dacfd437e6a872a0a66d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **222.5 MB (222518023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e02413e87fccf1966bd2d9e2f86469621cdf30b4f3acbf1ddce7e42976b20e06`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:42 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:42 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:42 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:42 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:42 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5e4961b5bc9a380640bf1ce1543f75be849311201b6dbab47e88654ffc74f0a`  
		Last Modified: Wed, 09 Dec 2026 22:12:06 GMT  
		Size: 169.0 MB (169031736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:483d43e4992861116a198bb10af071d78226a9a2704a594416c798865ab95c24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5341827 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f46ec73c01eb14eeed83f576a708eedb985511e408c795336767fdbb456d53b0`

```dockerfile
```

-	Layers:
	-	`sha256:620dbec6fb655e6c8e5da389528950afc8192186f9c93b69865e69bd3a81ac33`  
		Last Modified: Wed, 09 Dec 2026 22:12:02 GMT  
		Size: 5.3 MB (5330983 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5809c56ebbb7527084f201ebb369fefd40267dbd5f400c90a26a726ba6f59c4`  
		Last Modified: Wed, 09 Dec 2026 22:12:02 GMT  
		Size: 10.8 KB (10844 bytes)  
		MIME: application/vnd.in-toto+json
