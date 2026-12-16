## `amazoncorretto:17-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:14b19ef5fff250f3f9f9755d9a879362b8847b2f60709f3e41b330493ddfb237
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:c338e3449a50c405759ab225844b7a3f9d625991e6647fab9aca85c1d5bbabc4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.2 MB (127226272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61b7971880f4bc73639e3ea46ea88ed33a06379a5b70a50ed0386dfeab1ed0e2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:21:27 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:21:27 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:21:27 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:21:27 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:21:27 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:21:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab2dd2917683a5eb6b2e4e258bc0183824150b17f3e0a2ba28ba4e3469830268`  
		Last Modified: Wed, 16 Dec 2026 03:22:13 GMT  
		Size: 81.5 MB (81461407 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:46eb26d95427d0328efe1bbd76810a011757e761a5b0939eb041e023619f0f3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2981265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a31baffc03f3fa838693c8870b16ab4a7fa6755b30af03896185d66bcce4596c`

```dockerfile
```

-	Layers:
	-	`sha256:cdd6dfd1d4dedff043bc7036a260b24421977d48378cffe8586f6f79e4224c61`  
		Last Modified: Wed, 16 Dec 2026 03:22:11 GMT  
		Size: 3.0 MB (2972310 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c07d863f8a0182698e0577e4f717a25324e106c64b6b95e35fe99b5dcc64c16`  
		Last Modified: Wed, 16 Dec 2026 03:22:10 GMT  
		Size: 9.0 KB (8955 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:7f9d6750e582de6f1fa3ec4053b22f82e6f190599cfb85e1d62f13673279ac35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.1 MB (123134996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abd8394e44159fb11bd62b80555ba6cd736827408cdacabf2a53a9640275a7be`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:51:25 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:51:25 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:51:25 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:51:25 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:51:25 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:51:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6195e0e4903365aa01e0a0afd846807a602fdfb156ffbd6189d3f844928c9352`  
		Last Modified: Wed, 16 Dec 2026 03:52:09 GMT  
		Size: 80.4 MB (80388492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b3d86b8dc16e7fb8830a63a1f7f12a0c8dd86bf6ada696fee61e761f097ec0a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2980670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64f24a47ec0c0c199882b9f2ac4a4c9c6342ba5713713f037898ac27620a3f55`

```dockerfile
```

-	Layers:
	-	`sha256:bc9778b12def4abeae2f2c14b49cbdcafd087e68bb69e4663407ce946ae937af`  
		Last Modified: Wed, 16 Dec 2026 03:52:07 GMT  
		Size: 3.0 MB (2971634 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b938d8f095ec8f41cb801e8b82df2152e4647f6e688d697c957806bb40a301c`  
		Last Modified: Wed, 16 Dec 2026 03:52:07 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
