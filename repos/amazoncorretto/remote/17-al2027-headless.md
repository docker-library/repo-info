## `amazoncorretto:17-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:75638156f2c47122a0ef71c86c7c763954f2f798864c9e48f55f3f09522fbce9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:49ef778d1ee0bbd2297c4b1b4ee7c8b2378f4685b9d72225f93dc54a56b7470b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.2 MB (127220592 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:564da376340cbabc1ace6d89d9052e1c64cb63bd95561da3a409762f48075e84`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:04 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:04 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:22:14 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:22:14 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:22:14 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:22:14 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:22:14 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:22:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:9888c9cbdd96cc6ce836d99dd5b116d61a59b19b9461c38d27c9aae862c6f804`  
		Last Modified: Sat, 26 Dec 2026 23:05:15 GMT  
		Size: 45.8 MB (45758768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbe490fc020fa560195f5176480c30c9262d6c94ec08b61bc7f5f1bafd509206`  
		Last Modified: Sat, 26 Dec 2026 23:22:52 GMT  
		Size: 81.5 MB (81461824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:dffcd9ae468e4f6588d867c0d4d9af64e805c86f86781e5a36eaeb90ffe5a107
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2973615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e4f1fd053720d411608f3f4f8ac133ed4e7ce04c22d79cd6383f14a9a81c4a4`

```dockerfile
```

-	Layers:
	-	`sha256:59c5a89cf01a5beb312d7bfacfa03593072fb31ffcb98cbbe25914bcab5ca965`  
		Last Modified: Sat, 26 Dec 2026 23:22:50 GMT  
		Size: 3.0 MB (2964659 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1cb880cce2f3b46a9dfba45f30dfdfa4200ec43dc0a39906489a3d1be37e182f`  
		Last Modified: Sat, 26 Dec 2026 23:22:50 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:eeef619750b3f8f2101533c1bb31c212c3e24372a6012403fb1051ed1146463b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.1 MB (123146799 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cecc6d63b823a995482c3276e4b0e10d13c573e874e1813869f9e96b9fc2bdc8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:28:48 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:28:48 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:28:48 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:28:48 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:28:48 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:28:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:f7f2a8e07b6405bd2c2f71ae4672bc0e3b3838cb1f1f3b330eca4d53568d7acd`  
		Last Modified: Sat, 26 Dec 2026 23:07:23 GMT  
		Size: 42.7 MB (42749530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d6caa9dfef3df973f72b10948bcb66212766c8e181391a9f33308b148ee12e7`  
		Last Modified: Sat, 26 Dec 2026 23:29:30 GMT  
		Size: 80.4 MB (80397269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e4987ff6464cbf1adb36c37cb0c3e28417771968f8c475971a84728929031dbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2973019 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9db1401c2998956cef24297fa90562aef4ab1c4f2ee380c4b929b6b7cb136336`

```dockerfile
```

-	Layers:
	-	`sha256:4c4a8c162a8ec60af915c6eeee99e5be9e5061313ec222e955a55be843bf7f7c`  
		Last Modified: Sat, 26 Dec 2026 23:29:28 GMT  
		Size: 3.0 MB (2963983 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:047f643a4a16d68f3ffbde659da5ea6e3dd02ec9f193028423079170b7134f4c`  
		Last Modified: Sat, 26 Dec 2026 23:29:28 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
