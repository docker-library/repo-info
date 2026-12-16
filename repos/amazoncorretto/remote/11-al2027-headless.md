## `amazoncorretto:11-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:7e3ddbbe4b0252b5f6495c5851d33592534bbc561098d1ddc0f7a3138989c868
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:70d472440977e727c72f6281f7fdab2aa494859b6901c3e96cbd6e4873232c7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.8 MB (120757231 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1604773be81da38ce884344707d72a87146b6450049ac4f1760a753a724fcaa8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:19:12 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:19:12 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:19:12 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:19:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:19:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f72f120bdd0ad9ca0dbc3b73d96414a2c2f0e38a396c0b3033d9998efe368b14`  
		Last Modified: Wed, 16 Dec 2026 03:19:54 GMT  
		Size: 75.0 MB (74992366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9375d386f88de154639675434c7af66a989f60d5cae3bdb8d70125540edc832f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2994275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85badf25ad00898ab100bb80465173e957b3420fdffe3ce770bb547ea8310144`

```dockerfile
```

-	Layers:
	-	`sha256:2767dbc5f570331eabb0823508c6477a65c4027af5b290c1871bead9bbfc3b59`  
		Last Modified: Wed, 16 Dec 2026 03:19:52 GMT  
		Size: 3.0 MB (2985418 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57be28971289c26333de9baade9b9463769ae7468033d4cd2f895fb00e88abfe`  
		Last Modified: Wed, 16 Dec 2026 03:19:52 GMT  
		Size: 8.9 KB (8857 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:7800378951c340b3717ef2ff53d38516163f92b4f7f26349e5c3221bc46b53c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116461127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09d31cfbc61b77e37ae819ba9e2e5e65617c19045b0117c30ec438266dc65a45`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:19 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:50:19 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:50:19 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:50:19 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:19 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aca06e14373cfff236e69690d1939f8589887858862ce40eaac2f16ac3a4ba06`  
		Last Modified: Wed, 16 Dec 2026 03:51:06 GMT  
		Size: 73.7 MB (73714623 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1df7e5c00f2f1368ba9adcb34ac5417a30f2758bb8ceeb7bbfea1e51c6154959
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2994508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11c81ce8dfe907c03ddd2ea733f5ad934f90ca65a682d47064bb4984f82e036d`

```dockerfile
```

-	Layers:
	-	`sha256:20ee805cf09daecb9da14fa4b27f26d595e810646f990cad47c9d180a8a00963`  
		Last Modified: Wed, 16 Dec 2026 03:51:05 GMT  
		Size: 3.0 MB (2985571 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1fdb774f8b25ab27c009ee5eb4842f01a868e8c7a0b9337964d4331153adbad`  
		Last Modified: Wed, 16 Dec 2026 03:51:04 GMT  
		Size: 8.9 KB (8937 bytes)  
		MIME: application/vnd.in-toto+json
