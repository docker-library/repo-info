## `amazoncorretto:27-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:30d4be429f3ed28717c8bc6a1d6ac77659bc8f3f733b4cd68add852bd143def0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:a0213d2598f8a01be9b0b3d19811e754d41545218b6e62af0f59823dff9d1465
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.9 MB (151926262 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29b0a201b9f2fc22a2d5af4b8ff941d73179911b03d9c1619beff6864ed4dfd8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:25:01 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:25:01 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:25:01 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:25:01 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:25:01 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:25:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b316906d3eafa4e3e1ab1f7a48e1869f80fc122fea7e744be7c6124ea127564f`  
		Last Modified: Wed, 16 Dec 2026 03:26:06 GMT  
		Size: 106.2 MB (106161397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:dd5f10512c09e53b850b3ef3657b0142fb57f030d927e20424abb362d6df8645
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3201121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5009e728cf440c81a82355c2e5d961d468000d7cde60fcf5ed0862c75b71674c`

```dockerfile
```

-	Layers:
	-	`sha256:f39efa9c82459336bb3078455fa19ba0848fca9f5d5fb58f08bc5a55c479397d`  
		Last Modified: Wed, 16 Dec 2026 03:26:04 GMT  
		Size: 3.2 MB (3191997 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c14afe830ead6ed2cc50aeb2fa6dc46a5a81991e1df672ab9c1dd68685c299f`  
		Last Modified: Wed, 16 Dec 2026 03:26:04 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:9c567519c675ea8cacb5c04302ffb18f44298356a636e80ea564b74e40d003bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.2 MB (147209963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:324e98419388d46478bafa9c117010c4fe6da2ce8f25557432962e2f215fbf25`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:54:16 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:54:16 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:54:16 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:54:16 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:54:16 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:54:16 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:716caa2acb00685d6ae17b463ef31e320d71d7c37a35ec0b0f17ccad9c6d53ca`  
		Last Modified: Wed, 16 Dec 2026 03:55:02 GMT  
		Size: 104.5 MB (104463459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d123b3f9892dc7f840602e32e63bc1e28d1abe45a909501c903db607768d6c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3200535 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:141254cc47cae8cdce9a5253bd9d1f14a76c8fd64f7894dfd521d8722ce69c2c`

```dockerfile
```

-	Layers:
	-	`sha256:d9243fa621ee399410652c93aec00da3dacfddcecb1f2af33e44e4ac2295f140`  
		Last Modified: Wed, 16 Dec 2026 03:55:00 GMT  
		Size: 3.2 MB (3191331 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce8b3c98265fe7dcef1e47b0dc908ca713dd8ab04afc9319ffc7c765cfc4bfb9`  
		Last Modified: Wed, 16 Dec 2026 03:55:00 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
