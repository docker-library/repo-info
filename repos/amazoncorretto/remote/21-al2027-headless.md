## `amazoncorretto:21-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:965c0880d68b51bdc925ba33e4c1fe8ebfdbf9f1c7d1883dacad51ea3ce578d2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:df8fd4302f61154eb18681385376bc4a583282446596187f5c3e30dd88e66390
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134201935 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5b3464aa642bb4901ab84dd814c969701828faa0145311a496560bedb3a2da9`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:21 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:10:21 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:10:21 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:21 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:21 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3a0b8c6b1e6870f488c79b1ee759a5fb0abd1afb8f6e11da33ae78aff9cbd73`  
		Last Modified: Sat, 12 Dec 2026 00:10:38 GMT  
		Size: 88.4 MB (88437070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d399742eab8348bf49dad384be06929c0c404d9c65dd2bbe0ba29a10b06b0d5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2957139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:578c0e548d56ee5ee01b084a1b962f88d1a0a49a8c401bc228b7e28cc2ae623e`

```dockerfile
```

-	Layers:
	-	`sha256:12fe5ea3a5cbcdd76407849d07d19512373100d3b2fd59922c9ef46c413bdea3`  
		Last Modified: Sat, 12 Dec 2026 00:10:35 GMT  
		Size: 2.9 MB (2948183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f7c1874e32855976f8d1415d1ca9fd147f0be6c08fbac118982f37e576cce0bb`  
		Last Modified: Sat, 12 Dec 2026 00:10:35 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:1d5bdb006dfa6d9648d578d23f13588c74e3ab88ef7959a06ff6bf0b56ea7657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.7 MB (129733453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b98f363d2f3068844dcd74f374ae33352cf636eb435b07352d8e4c7d7db046e9`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:55 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:21 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:11:21 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:11:21 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:21 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:21 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e8ee77b9ab608fd4d1a41ca051c2646641d5aeecc9c4a57b05b4fa2e862c287`  
		Last Modified: Sat, 12 Dec 2026 00:11:39 GMT  
		Size: 87.0 MB (86986949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9d0065acc3a14a5a1ed1bebc65858f24371979e067eb041cbfacbeeb4a8157de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2956545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fce931e4d0dfb233c457c0f92aa0bdae590c8c88d710257de308389aab2c938`

```dockerfile
```

-	Layers:
	-	`sha256:e48715be77e18362b569b5e67798d3a7860ae746acb3296591474629fb70c685`  
		Last Modified: Sat, 12 Dec 2026 00:11:37 GMT  
		Size: 2.9 MB (2947509 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cfa9897925b3f439b734f5d56439bc40fffc6c47929edab28d847a33e37546b8`  
		Last Modified: Sat, 12 Dec 2026 00:11:37 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
