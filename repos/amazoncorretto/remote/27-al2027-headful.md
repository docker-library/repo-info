## `amazoncorretto:27-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:829ba3d374dac42816c5a3bd9abaa6f6a0abac9e4a9e9cc678fb8e7c53109daa
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:2940afc327bf30b4830fd667461530fa3e6c8ac4d269fc6c682483e3b6156066
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.9 MB (151921704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97856f3ceea6aff959382364f4fe14d677303ff6a974dc9f9de2cb97a71314b6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:04 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:04 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:24:54 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:24:54 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:24:54 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:24:54 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:24:54 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:24:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:9888c9cbdd96cc6ce836d99dd5b116d61a59b19b9461c38d27c9aae862c6f804`  
		Last Modified: Sat, 26 Dec 2026 23:05:15 GMT  
		Size: 45.8 MB (45758768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:239665684a2845a9c44b0fb4e3d3c158582675f2f613a815482a5fe6832cf739`  
		Last Modified: Sat, 26 Dec 2026 23:25:34 GMT  
		Size: 106.2 MB (106162936 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9ba265697698e3ead7f115137d8740c970d37ca9315da3cf5cef116f63851ffb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3193470 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f75073a4551d033c58b23336be1a416124cc6b221e9085db40d6f50f0f2eda8`

```dockerfile
```

-	Layers:
	-	`sha256:7f0563fac2722aa80c5ae820e514c3456d3aedb1dbd7c7a46c5230ad494521c1`  
		Last Modified: Sat, 26 Dec 2026 23:25:32 GMT  
		Size: 3.2 MB (3184346 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cc839b163cc98e1de10ab8f3c541ff9bd286bb8779153b6b02718e48028617bb`  
		Last Modified: Sat, 26 Dec 2026 23:25:31 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:74b7efde3c331c728fa74a83a5a15266bca718ef366648752e1969269215380a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.2 MB (147217306 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7392470509ef885238ae40d0d94faeee3dd891fe0fd730edd08cea93d008260a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:31:39 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:31:39 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:31:39 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:31:39 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:31:39 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:31:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:f7f2a8e07b6405bd2c2f71ae4672bc0e3b3838cb1f1f3b330eca4d53568d7acd`  
		Last Modified: Sat, 26 Dec 2026 23:07:23 GMT  
		Size: 42.7 MB (42749530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ada40c29e7fbbb200bfd82c48a6fa1cfb434834ee7d2541e613e60f93df9a46a`  
		Last Modified: Sat, 26 Dec 2026 23:32:23 GMT  
		Size: 104.5 MB (104467776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:54996e4c264142b6557bdf3d84b99e794dd1e253c762149373a2a3e945d924f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3192883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c042054809375b6174e854efb165207f80e40fafbe809b9c909e126e1c488268`

```dockerfile
```

-	Layers:
	-	`sha256:5e23e12029a1266d7be7011047cb9da94feb587658631870d445de91a68e51e6`  
		Last Modified: Sat, 26 Dec 2026 23:32:21 GMT  
		Size: 3.2 MB (3183680 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09c215661fd6b313d9b2d2eac3b3d43cf4f9edf0e1f19556c6fa1f9177361767`  
		Last Modified: Sat, 26 Dec 2026 23:32:21 GMT  
		Size: 9.2 KB (9203 bytes)  
		MIME: application/vnd.in-toto+json
