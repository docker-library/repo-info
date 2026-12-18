## `amazoncorretto:11-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:8779dfcaabb37fce816803fdf081326232c0c7b20cf700330199408672f93031
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:bc0b0f43415ca59134fe182956f6248b445d14b88e096b2b717c1a8666685c06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122937702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35127a48bcb3e1545be02af9eb55e08d3392945bc436877694bfe2d848223a1e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:43 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:43 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:39 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:39 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:39 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:39 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:68919e20c69c94f869c1fda3630cd21758dec14176dd344ef1d5a67fd50b8627`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 45.8 MB (45760057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6daf476d604874f98ff6446144f341618c868e718ee144e4e80ec2d303b88f4`  
		Last Modified: Thu, 17 Dec 2026 22:11:19 GMT  
		Size: 77.2 MB (77177645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:415ff9250555465ff41a0adf5e8fc0a91b60c5010f788938ce014d1b61ecd349
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3197366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d508b0921b067bdee30135d961b18c25b926e514810bb2c67ace6650c60c33b`

```dockerfile
```

-	Layers:
	-	`sha256:467ae0869fd6a206e694a01f2f22ae057b8d2adc1ee5d97674b47a9b90fa2e93`  
		Last Modified: Thu, 17 Dec 2026 22:11:17 GMT  
		Size: 3.2 MB (3188383 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d81a221f08fd39d221f377a2e81b978d29377225daa9a3e1867b033e1ba66741`  
		Last Modified: Thu, 17 Dec 2026 22:11:17 GMT  
		Size: 9.0 KB (8983 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:95e87bcd05e8ed0ec908b88c5e60bf703f0bb081fa16d4baf21978a98c6f603b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.6 MB (118623480 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b458ac7f9cf421474de4665542848aed2a255f0b32ed237644b8cbce71060af`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:42 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:30 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:30 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:30 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:30 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:b7a18cb321c0448e205c261cc482fc72438008c533492a02da52c4be08f13418`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 42.8 MB (42750477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d15cecd06f250413366c882f94dd8bb3a628efc815c442a192a199278948217`  
		Last Modified: Thu, 17 Dec 2026 22:11:13 GMT  
		Size: 75.9 MB (75873003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c230c1e43e08f516032e8e415dcc319e0f1a783cef16787d19a7f5d4923484fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3197604 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b28f78830b1a62c183f921aa889afa896e4124e11e8194a3a47e42cbb08f7da`

```dockerfile
```

-	Layers:
	-	`sha256:f6c98a6677abf518a5a9215c338c509604b67d18ca29613825e99ddedada7d72`  
		Last Modified: Thu, 17 Dec 2026 22:11:12 GMT  
		Size: 3.2 MB (3188539 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f97663edf71967f01d4b5ec454396251fb7a1c937e29990ed9af955edb66356`  
		Last Modified: Thu, 17 Dec 2026 22:11:12 GMT  
		Size: 9.1 KB (9065 bytes)  
		MIME: application/vnd.in-toto+json
