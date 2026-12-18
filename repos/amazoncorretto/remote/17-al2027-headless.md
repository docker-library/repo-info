## `amazoncorretto:17-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:2d3b7832ebc6ba39191a149c33645af235fec052107ae0c1d5a3ecfe95dea00e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:c517996442d1cbe1b0276f15e97eb0502506308935bc40ab778084d30d87ead6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.2 MB (127222048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93ae2f734c6abbd81b0f21bb53d1442a6fe9260072908679033fe28a04a2397e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:43 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:43 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:32 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:32 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:32 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:32 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:32 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:68919e20c69c94f869c1fda3630cd21758dec14176dd344ef1d5a67fd50b8627`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 45.8 MB (45760057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76dbd23b33847ccb230aca4a62126f42b65be310a5fe8a6c05fe1a4bda722afb`  
		Last Modified: Thu, 17 Dec 2026 22:12:11 GMT  
		Size: 81.5 MB (81461991 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7b4a799e18a1131da50b43d574a5eefad206fac8a04d5b7405439138a7c06ffe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2972838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2504fa7e18c98f0585757dc7be2399eb3d77cc1c39082e3d233c72697a742f11`

```dockerfile
```

-	Layers:
	-	`sha256:d922c56815b0e860eca2ab696db373ae9c4b2ecbcefdfb38964e2180d7c3df6d`  
		Last Modified: Thu, 17 Dec 2026 22:12:09 GMT  
		Size: 3.0 MB (2963882 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e48cbcf77237874e774992fa1c640d9fe914ba6f241b690310d8f37f39116c`  
		Last Modified: Thu, 17 Dec 2026 22:12:09 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a937e28e1a726f24bbedf8a6e989f487aab00c669a339df5c6e74e390feba708
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.1 MB (123148425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9e546246ca85558205b07b2cead0d0067c83906c8d7df4f83ee109e0441e298`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:42 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:26 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:26 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:26 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:26 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:26 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:b7a18cb321c0448e205c261cc482fc72438008c533492a02da52c4be08f13418`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 42.8 MB (42750477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20a70baec58509cbac85551b633ad3acc31018435fa67b5362028dbfb9971cd0`  
		Last Modified: Thu, 17 Dec 2026 22:12:10 GMT  
		Size: 80.4 MB (80397948 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3b7d0ca17a5e85878a6a951e878a1ac4c6069b2ab0c8e047b65c3b027ed6931b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2972241 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2ae6b39d7f2ad6e74ec85d2a6df3ac327774b2eadad2ad33b38ed3430a1ea93`

```dockerfile
```

-	Layers:
	-	`sha256:7a7ecb6f8708ec2acd69eb26546e02ffe787180886340796280fcad13e662d23`  
		Last Modified: Thu, 17 Dec 2026 22:12:08 GMT  
		Size: 3.0 MB (2963206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d863bfbe6893e415d84345e9ae10a491957f038a2622648b1e3a0c2c1a395802`  
		Last Modified: Thu, 17 Dec 2026 22:12:07 GMT  
		Size: 9.0 KB (9035 bytes)  
		MIME: application/vnd.in-toto+json
