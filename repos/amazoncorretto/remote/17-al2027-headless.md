## `amazoncorretto:17-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:639846a66f6c04f4954aa7b17a542e2a9e3e92a50b114a364ab6b425728a03b0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:76ed219eb29fbb5c7bfe26113ba6cec3ce4491ef1e2635388270b756fea082ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.2 MB (127226201 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:895ad9d2cfbba5fc822cf53abdbdf285c90914d27bcacce96b1399ec3d26a16f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:34 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:34 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:09:34 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:09:34 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:34 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a0c4b036dd4d59249b58380b44a23d2f628abdb20b5db1fcb7555b318fb12c8`  
		Last Modified: Sat, 12 Dec 2026 00:09:50 GMT  
		Size: 81.5 MB (81461336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:664113d3bef54d3124c4669885995acd63eeff32f3be62ebb7aef104c4c22cc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2955513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec5c107d4454b7cc5f8aa795359fabaecf246a2ed361deee3f559fc4dfbccb87`

```dockerfile
```

-	Layers:
	-	`sha256:acbde3479eaec4968d41e7246854dca3306a51436278a9439410bd87bdf6caf8`  
		Last Modified: Sat, 12 Dec 2026 00:09:49 GMT  
		Size: 2.9 MB (2946557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd65ca21798efe47fa759631047cd135d566024b84402af0ab04947373cec816`  
		Last Modified: Sat, 12 Dec 2026 00:09:48 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:90f426a8affa708e29ed5cbd67c96bbd0911447206b312d5eab99e2001fd7d04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.1 MB (123134959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f002f5aedf639b1adea198c9593d9b3459786022d7fe7d3702cde5e0c9606d1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:55 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:30 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:30 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:30 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:30 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:30 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cd9abbfc72536274e1945a558826c67b05bf2abc51941ec3da844e7fd1fb7c8`  
		Last Modified: Sat, 12 Dec 2026 00:10:47 GMT  
		Size: 80.4 MB (80388455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a24f1f5f80a7dd973fe26784439a8aa6581eb95ad241409936529702aee4b253
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2954917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d18980435e01707bf05af1384407f70727442c06e545ad562bcbca0302a968e4`

```dockerfile
```

-	Layers:
	-	`sha256:cedd1cde63d532bf6e291281c71e050ae9cd0b35895bc3d238199264482c1a70`  
		Last Modified: Sat, 12 Dec 2026 00:10:45 GMT  
		Size: 2.9 MB (2945881 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94b6e3b90b713d640b06dd73539bc71d8a243138836acfc52d77289998784d9a`  
		Last Modified: Sat, 12 Dec 2026 00:10:44 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
