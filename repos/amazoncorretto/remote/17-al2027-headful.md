## `amazoncorretto:17-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:962831fd2529ec46d09ce48726170d80ea42390dc184c85658aeedf5b4cda986
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:d60d705882c7f5212396d96534f9900298ce45efa0ce350244952a7e27a0561c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.4 MB (129439158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5efd754e6f694c4328a20f2ef81681c4591ee23a585f2faf251cc81adb25a2e3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:21:20 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:21:20 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:21:20 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:21:20 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:21:20 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:21:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20f78db0d7aa28f9c1392e3e6cb64abbe85f4cbc3d5ff552d4c7901fe725018d`  
		Last Modified: Wed, 16 Dec 2026 03:22:07 GMT  
		Size: 83.7 MB (83674293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1af598f6ce56bff654253c8f3021acc95e8d0019099c2d978f49ff85178dbefb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3192838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3146ca12b040d8ced4fbd5112045f79848832ecfa99d397442f2079f8e9cfce4`

```dockerfile
```

-	Layers:
	-	`sha256:5e992362608762900d51733172c0db25a56d30e3ba5d93dde4bf1f8e6e1554fe`  
		Last Modified: Wed, 16 Dec 2026 03:22:05 GMT  
		Size: 3.2 MB (3183711 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:413cc8ecf3237431a4614ca2b28bc450231e5f19d122d33ad488184b116912aa`  
		Last Modified: Wed, 16 Dec 2026 03:22:04 GMT  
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
