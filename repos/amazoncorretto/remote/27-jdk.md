## `amazoncorretto:27-jdk`

```console
$ docker pull amazoncorretto@sha256:69952d00cc7e6eaf9d325275d98d3336ce3f0e1bcdb45731772e610e72eecd18
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:3c1b8712f482813c7e9a72f579090a47f321c516e665de499c685593bcdba811
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **246.6 MB (246589014 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea4bbe683cf02c5c405715999a7a1e4f9ddd50a617dbc81f30c6e04518ae38db`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:30 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 01:12:30 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 01:12:30 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:30 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:30 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90bf5c25cd388f224e403820aae9f52a6e16068ce7f4bdecb0dcc79fe6ef76e8`  
		Last Modified: Fri, 04 Dec 2026 01:12:53 GMT  
		Size: 192.0 MB (192023180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:21ae5bafb0a38e425f3d9c9ee25a4b099d09a41ab093445af1923ebc40510bf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5345975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f04e024b9bf4a6778bf18d07f18da6c5123800e4cf150452375c16def1a4566`

```dockerfile
```

-	Layers:
	-	`sha256:b3d7ae3c3a32a80099eb29497ec21b92d7b7a9e0aeb73fe219cb9c3d6a280558`  
		Last Modified: Fri, 04 Dec 2026 01:12:49 GMT  
		Size: 5.3 MB (5335269 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4c15d0449fdc48385ba5322707f625ed8cda45337af90dfa017323b0f2c7a100`  
		Last Modified: Fri, 04 Dec 2026 01:12:49 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:5dedbf919d1bb0ed16a4aad5dd20cd126833d6706c44e3060b2b32a777edf41a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.6 MB (243639280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ebee4463a22d12a0bdd5a3770b959251ede7dd3ff304e9ac3cbe45bec71e578`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:21 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 01:12:21 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 01:12:21 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:21 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:21 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe5afd193e0f5da9f24e98659f707b9eaa68e5859d120405bb3f6ad9b2838803`  
		Last Modified: Fri, 04 Dec 2026 01:12:46 GMT  
		Size: 190.2 MB (190189911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c67859d4deee127742a6a70f2ee51bf59c7fa5cc639502bca382252351966cf6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5345074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95ff19047b6cea34002c53ffb683b380e2903721429803876362a1c95519748a`

```dockerfile
```

-	Layers:
	-	`sha256:8bb9e9af8808731ea6e34460c3571cdae88583baa060d121b37de16b8a3806ed`  
		Last Modified: Fri, 04 Dec 2026 01:12:42 GMT  
		Size: 5.3 MB (5334240 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6e6e59d97674a910bf0d9bff5680e243800837d4620793b50e53042112c3d0ec`  
		Last Modified: Fri, 04 Dec 2026 01:12:42 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
