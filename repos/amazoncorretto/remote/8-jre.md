## `amazoncorretto:8-jre`

```console
$ docker pull amazoncorretto@sha256:09af478ca33385799c8d70eceec14656cf5474e8ec8d9ac558808cb3da9ca9d5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:259fa20e276ab3d2f3752bc45c81dff68dfc1300c91131847da91acecc54c32b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.4 MB (109363432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ec1f6cee344de47ce08b2dcb66065cd9d2989635e2f8bb81a6c58bff983fd4b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:18:10 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:18:10 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:18:10 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:18:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a6b5707a1c8a3b7b93f529daaec6ecc9336f915cb04ac19f8b62b30fbec4038`  
		Last Modified: Wed, 16 Dec 2026 03:18:47 GMT  
		Size: 54.7 MB (54739541 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f241ad29d59afcda3ec15efc5fa37b35fbe1dcbc9d1f1104ebf9e713827fde89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5281378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:690fb74604dc27294221bbcd201daa59d22440daabf9e8690fe765d371beb665`

```dockerfile
```

-	Layers:
	-	`sha256:112c12f74a496cca72a462503c555d2c8933d6511a7f9de27dfb616bb94b8d0b`  
		Last Modified: Wed, 16 Dec 2026 03:18:45 GMT  
		Size: 5.3 MB (5271591 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ee06eba03cdf565d859022d97d485db31c5cdd5aaf0e98031273a39c265ed97a`  
		Last Modified: Wed, 16 Dec 2026 03:18:45 GMT  
		Size: 9.8 KB (9787 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:d981a4b1c44620ee6125f277e173f945a3a00077898dd23b2253e33abe029fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.0 MB (107966537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb94096fe8d1aaaaf3cce34cc5269defe0bcb56f4d4a8a92f80e7d7b757beba6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:49:24 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:49:24 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:49:24 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:49:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2ad8be53477e61b9f6e80862a873010721fba41b8aa619f4d04eb5e0af26e2e`  
		Last Modified: Wed, 16 Dec 2026 03:50:06 GMT  
		Size: 54.5 MB (54478743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a2ce9d0dbcdbf8c20146d0312e50427b991af74e7ebaf2666c6ecb3fab83d39e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5281163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc2cb2bc145355a2c58d673043154f04c4220f875566145f9b23a42ff8893b94`

```dockerfile
```

-	Layers:
	-	`sha256:bf8d89c0ff48d712d7f5d6f06758516545eba14670b8c8aa6ac182abe981d515`  
		Last Modified: Wed, 16 Dec 2026 03:50:05 GMT  
		Size: 5.3 MB (5271284 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:56c723c9c743f72e0177b5c7e5c55f4bdd6a022e83914251e302f813b77eb472`  
		Last Modified: Wed, 16 Dec 2026 03:50:04 GMT  
		Size: 9.9 KB (9879 bytes)  
		MIME: application/vnd.in-toto+json
