## `amazoncorretto:27-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:b9a50d5ca89c35139f919628d62cb94afa7687d749d0305338c8454d5da50d4c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:1bee182dea447f500e69e00a91eaf3f97d18a115a73c9879667adafe8b461e1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.9 MB (151922454 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1f3ed9862da2c2760f60603de044789aea59e47f0d81c0a8cfec1bfe7261cde`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:43 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:43 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:13 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:14:13 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:14:13 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:14:13 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:14:13 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:14:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:68919e20c69c94f869c1fda3630cd21758dec14176dd344ef1d5a67fd50b8627`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 45.8 MB (45760057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe24001086cbe5e3a8ef35ccb33f3036f801320695c47f72b0b804337c52afc1`  
		Last Modified: Thu, 17 Dec 2026 22:14:55 GMT  
		Size: 106.2 MB (106162397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6254f206048a09dbaf174dbdcda7efdf34c0613f53a0a21cbaa3ad473e8a8a6a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3192693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42352f277a8e4c00e71ef41c3ea12a5c20cd19254df095853472632a4900efd1`

```dockerfile
```

-	Layers:
	-	`sha256:100f1bfd8bc304f9a3d5745eb692595750238d0a4e428d53da68bc87acb13a9d`  
		Last Modified: Thu, 17 Dec 2026 22:14:53 GMT  
		Size: 3.2 MB (3183569 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b98f2555942f50eb76fd41f6e2659ba6318188b02f74efb52aef6a71bdd6cf47`  
		Last Modified: Thu, 17 Dec 2026 22:14:52 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:7f8c2c29310cc6999adc27d9f78daed54aba61d4917e147ef5ef5508c2444288
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.2 MB (147215498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c05ca441a92dc2b41926ecccac255fbf9caf68340241a49ceb0e4d700a36984`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:42 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:30 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:14:30 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:14:30 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:14:30 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:14:30 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:14:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:b7a18cb321c0448e205c261cc482fc72438008c533492a02da52c4be08f13418`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 42.8 MB (42750477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6765a9f0bbad7c2dc43b3a6fcf495715423b134e29a2194dcc84c62e96ce874`  
		Last Modified: Thu, 17 Dec 2026 22:15:17 GMT  
		Size: 104.5 MB (104465021 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:04d6f87e919dfc6e5860018fd7aac36982fb009185b4e68648e6dbcac7838248
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3192106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e820eabe13a5e2ca627f57f67c6f4d0291fd4426d9ff95b6bb98e4d9bd2abea9`

```dockerfile
```

-	Layers:
	-	`sha256:6d805000deb51128f0e9afa524dc435160c959b624e8b22320b3b4a4406beb6f`  
		Last Modified: Thu, 17 Dec 2026 22:15:15 GMT  
		Size: 3.2 MB (3182903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:85844fabc2ee6ab09750b2b1c7f081a97fa6fdaceb65d13ae5e64bc7927f86e4`  
		Last Modified: Thu, 17 Dec 2026 22:15:15 GMT  
		Size: 9.2 KB (9203 bytes)  
		MIME: application/vnd.in-toto+json
