## `amazoncorretto:21-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:43090687335255d9fc0507dad7089115432d60eb890154d5f885012e155dc834
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:95b6e556f1c13d92db4e766385ca9ebe05a61b0815bd53cd41c4a16434b7d4b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134195070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab3249fa646ac826761d55a31cf8736835e2a952b8a640238a0a615c74007156`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:04 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:04 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:05 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:23:05 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:23:05 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:05 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:05 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:9888c9cbdd96cc6ce836d99dd5b116d61a59b19b9461c38d27c9aae862c6f804`  
		Last Modified: Sat, 26 Dec 2026 23:05:15 GMT  
		Size: 45.8 MB (45758768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57d1712b572e587643b42665ec04a5484b1648879cbc0671faeb094f605dca68`  
		Last Modified: Sat, 26 Dec 2026 23:23:41 GMT  
		Size: 88.4 MB (88436302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3c44342119e4c73b88994b7106a04cc96c300e16028f7a77e50891af60b2ccc1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2975241 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb1438ad527da928cd6d94dbd3194c8c50161e11950b88b849b0babf78097521`

```dockerfile
```

-	Layers:
	-	`sha256:4b04ef8550d7e8f8dbaa0f40278a537e3b50a8dd327efeda8cda620188545471`  
		Last Modified: Sat, 26 Dec 2026 23:23:39 GMT  
		Size: 3.0 MB (2966285 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5a4e752d29bbccd585a81d3b11f7da829eed0f06fbc6bfe33d84b6c1780da85`  
		Last Modified: Sat, 26 Dec 2026 23:23:39 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:51e6a45571340f66d1c57fca37e0a5cf09723fb51916ca97fa1f0a5392397c49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.7 MB (129746801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fed2f92c58f7539bc46ce478ff95a9af029bdc0101018c324d02286446fb67ad`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:29:59 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:29:59 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:29:59 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:29:59 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:29:59 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:29:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:f7f2a8e07b6405bd2c2f71ae4672bc0e3b3838cb1f1f3b330eca4d53568d7acd`  
		Last Modified: Sat, 26 Dec 2026 23:07:23 GMT  
		Size: 42.7 MB (42749530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb15290832b5f1d25ec2693a034d796cc05d75df5f7c602d77c40a9302a4ecbf`  
		Last Modified: Sat, 26 Dec 2026 23:31:03 GMT  
		Size: 87.0 MB (86997271 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d99ef7b8d744e604c998cb386306111f8a10cebbeed177c8dcc7e389729b94f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2974647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9505d265dc9ece2904ee39dbc49a51bece0007a3a1cf6118b9c359c71545a038`

```dockerfile
```

-	Layers:
	-	`sha256:eba4f140f457f8ea049b9c12eb0f1b1d1bbf2a9e5099a36c7a6bfc887cb2bf1b`  
		Last Modified: Sat, 26 Dec 2026 23:31:01 GMT  
		Size: 3.0 MB (2965611 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:289c283bde23c56961e00d968f5b5b7ed7abbf3ddb4e58c47e58b75406ff4200`  
		Last Modified: Sat, 26 Dec 2026 23:31:00 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
