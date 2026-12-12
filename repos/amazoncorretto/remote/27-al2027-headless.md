## `amazoncorretto:27-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:d12c6d946ce3b789949dba1b6d367a3f8e60337d6353a204afd94d106719d3bd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:7bc218f1f00c34773737783587b205778962f21215c7663a1f296e2fc86134d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.7 MB (149749859 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a7557b7edebd202e829398ba55f9b986b12574468d1a85fe867f60d2d0a48bf`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:24 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:11:24 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:11:24 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:24 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:24 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86d67267afc205b3faecca57808b54678f69d13d3cc7c06d99dd9ac2309be5c7`  
		Last Modified: Sat, 12 Dec 2026 00:11:43 GMT  
		Size: 104.0 MB (103984994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3b1ce0b45b8deccd91e83783b80af5681d5060d1c68703cc7feacc30b9514f34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2963799 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e2d12f4cd4eb9bae1e1859824f623e1f10ce1ff94b9add440fa96eb971576bc`

```dockerfile
```

-	Layers:
	-	`sha256:8bc2a8a8eb585388bfe49f43b714034ea2d98de7459b8e7e19c7b5470cd02fd5`  
		Last Modified: Sat, 12 Dec 2026 00:11:41 GMT  
		Size: 3.0 MB (2954847 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1419bbe60dc64b96bee2df520a31fa399a0982e24a43298e8bfe63e308e72832`  
		Last Modified: Sat, 12 Dec 2026 00:11:40 GMT  
		Size: 9.0 KB (8952 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:03115df638f826c4208a56c52c85b3455bb57e1583438b58dc6e640e18dcb577
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.0 MB (145048371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2de9f9037e381ff2b945b5d9a93926ccf055b51ab650dd6bcb3d41d32bb7fc02`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:55 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:12:24 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:12:24 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:12:24 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:12:24 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:12:24 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:12:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3475c469ed45624c04efcb1eb247ff687576ec81f2f0e09f04e504ee9f671989`  
		Last Modified: Sat, 12 Dec 2026 00:12:42 GMT  
		Size: 102.3 MB (102301867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1f959c31e11fc72b5f097930e9b67af095d4a9646a9c4b0e5dbc9ad543dfbf88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2963211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d92772b3b57f1e2cdd4d29fd0406dc0f5e94415edbcb849096f95b3890c7f29`

```dockerfile
```

-	Layers:
	-	`sha256:21c497ac55aa4bc0d270218850c53480530f839d9a4c3d5b906a1c67827839a5`  
		Last Modified: Sat, 12 Dec 2026 00:12:40 GMT  
		Size: 3.0 MB (2954178 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89d877e4e6cc846d576285753fce7466f6ee8fafb3988e963081dd5cae8b627e`  
		Last Modified: Sat, 12 Dec 2026 00:12:39 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
