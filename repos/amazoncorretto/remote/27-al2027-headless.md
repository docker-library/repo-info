## `amazoncorretto:27-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:dd1604442090d49802e57daa05a3195fdd302b10ef9dd602a7175a781e75d064
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:999e0566d089206229ed8dd8c7444ffaeb15183a52fd52263c1a14d62cbb73ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.7 MB (149749846 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9ef475c75d0c94450dacc4529e231ac487fffffd27d7640c899322b974f47a1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:56 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:24:56 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:24:56 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:56 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:56 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cb9638473f40ff4082a2fd58071921cdc3ae0dfaa1d1ad7309546a207f6b50d`  
		Last Modified: Wed, 16 Dec 2026 03:25:41 GMT  
		Size: 104.0 MB (103984981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:95d0225b08dddeb02a8b734440f4d2893930e5b914e06d1bf1b863d5f5d4b164
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2989552 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9664560b4212485e840fb88da45606f1119171b8948331d93316fd3bff53361d`

```dockerfile
```

-	Layers:
	-	`sha256:55227925c6044dc4302c6527154d8c3def00fffc25eef6078739200a504c5c76`  
		Last Modified: Wed, 16 Dec 2026 03:25:38 GMT  
		Size: 3.0 MB (2980600 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c9436c679901e8fd17ea0624447d92914cd2ebe0d3f22cd95c5d5e34661aacb1`  
		Last Modified: Wed, 16 Dec 2026 03:25:38 GMT  
		Size: 9.0 KB (8952 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:c9b75944be90591d9955a2379902edfb59e00458d9ec4ef5a170ba680e71946f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.0 MB (145048395 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2f60a75643501bf1e565b9e4764fb1a4e98d39ace2fec929e8b38bfeac7dede`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:54:08 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:54:08 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:54:08 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:54:08 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:54:08 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:54:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1903d98cd77b7c360ad4b3c67c7ed3e8f231867e13e12f2863306d0b4d287c86`  
		Last Modified: Wed, 16 Dec 2026 03:54:56 GMT  
		Size: 102.3 MB (102301891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b4750b9172c0f55d6f8d9ff114d549842b7be5d8ce2df7635b2430c2d5d99a92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2988964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:faf83fc7c9713ce60ed5df8b879bdd3ce739696d5b39b2055ebcef7f44a98441`

```dockerfile
```

-	Layers:
	-	`sha256:59b326937c2e987070eb17100ea65e9b3552c4baaa6a0969f78a3b8a867e1967`  
		Last Modified: Wed, 16 Dec 2026 03:54:53 GMT  
		Size: 3.0 MB (2979931 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9236f58734db849e1102c35cf550b374c3d2ece79120d24442d06d012e592d34`  
		Last Modified: Wed, 16 Dec 2026 03:54:53 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
