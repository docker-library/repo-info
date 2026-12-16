## `amazoncorretto:17-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:461818fb421bd9e351896f95770def865de8e8878d45e2d087fcadd9bec5228e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:7a1849177062eeb35aea33845f52324780313902586a30041825c5645e572411
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.4 MB (129439162 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d6953447390adc2bd3e5ac0de5a9afa820560e3742c7c51425354f262363560`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:37 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:37 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:09:37 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:09:37 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:37 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76054361fb8e94ea425a7d061ad8f39699052f7eddb517e3564dfa7d5ba9e2e8`  
		Last Modified: Sat, 12 Dec 2026 00:09:54 GMT  
		Size: 83.7 MB (83674297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b856edccee191198adf307417eee662a5a69070926c3bc59f847a7e2474ebf7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3161698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3237bcab2a9f537902edf5b27b1d112cfe16e9c1c3f9475bf0248586f8db827`

```dockerfile
```

-	Layers:
	-	`sha256:b1e006061a34b0e8619909db038e059eaf9fab2e5fca0797ffad61ab82c1dcbc`  
		Last Modified: Sat, 12 Dec 2026 00:09:51 GMT  
		Size: 3.2 MB (3152571 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:35de8f1933fab6909a5cfd41fbc9c6f7660d7955acb0aff3655ebcc377f6a64f`  
		Last Modified: Sat, 12 Dec 2026 00:09:51 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:1e11c4d46fee61bf0ef646fab1514c051e9602573fbb8f35d5155f742debcdb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.3 MB (125313709 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:368c24c3dee833bb877bc2606700c1c9cfddb7dc24a15c148c9f55780614ad4f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:51:23 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:51:23 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:51:23 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:51:23 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:51:23 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:51:23 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b465dda1d91c24f5115bed2f0695638426f3ddfd314ada12be60ed0afde31202`  
		Last Modified: Wed, 16 Dec 2026 03:52:06 GMT  
		Size: 82.6 MB (82567205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f54f605a8461ee01e9417d9b2a9d76ff656aa17ba7f00dfa99bb1ba04418472d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3192245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e67400cd7fae981b78f5259a5cd6433b0f2997d3bb094aeae5c1420a114e4cd`

```dockerfile
```

-	Layers:
	-	`sha256:094ab8b7c22e25533bde1ca15f5f96a74bb11c19c98a7bbd7f466cc9fd7a5b27`  
		Last Modified: Wed, 16 Dec 2026 03:52:04 GMT  
		Size: 3.2 MB (3183038 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:626a5dce89b356164601d60acd57d0b82be34d997705938afb13a12deb3c1b05`  
		Last Modified: Wed, 16 Dec 2026 03:52:04 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
