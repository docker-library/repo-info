## `amazoncorretto:17-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:50f7e4722b007566441e348889aba67c60fd0356aba03e8ae252d3be75557aad
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:0ccabcaa5c4556a3ca2d3f313c002c2d8dfaff2c7a27465735327bce9e884a41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.4 MB (129433766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa8bd977f6e5a2cacd48338cd83be5ad9e2620fb5b640a4556812b5149f0d2c1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:04 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:04 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:22:29 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:22:29 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:22:29 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:22:29 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:22:29 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:22:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:9888c9cbdd96cc6ce836d99dd5b116d61a59b19b9461c38d27c9aae862c6f804`  
		Last Modified: Sat, 26 Dec 2026 23:05:15 GMT  
		Size: 45.8 MB (45758768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a81b9aae535019b8420cfa304f35e68ca28da7523a72cd0b91917fd838611edc`  
		Last Modified: Sat, 26 Dec 2026 23:23:10 GMT  
		Size: 83.7 MB (83674998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:449ef4ffebd5f5293dd1dd24b4ecc4006eade69b28912bad9a6d11a69e5b588e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3185187 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73ae93fa8e20f6fa786ab28083d1a1eaba703d011e0c4513379b910970ab9fdc`

```dockerfile
```

-	Layers:
	-	`sha256:b4d0276027ce8f50ffefc8226be7e4db10b9c60c5c83e9be4a13b6611d3ace51`  
		Last Modified: Sat, 26 Dec 2026 23:23:08 GMT  
		Size: 3.2 MB (3176060 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:117cebdefed757e52c003c9688aa764175eb087b63424550aa7a43fab6da7785`  
		Last Modified: Sat, 26 Dec 2026 23:23:08 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3e4dc01a982b346e889b913e87ed5d169ed4b0e5132b1dd2f237f4a08b2a704b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.3 MB (125321284 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1e178a1f502bd76daafcc5a81bf51602cb0c63d79f7cf9443541729a8e2763b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:28:57 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:28:57 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:28:57 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:28:57 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:28:57 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:28:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:f7f2a8e07b6405bd2c2f71ae4672bc0e3b3838cb1f1f3b330eca4d53568d7acd`  
		Last Modified: Sat, 26 Dec 2026 23:07:23 GMT  
		Size: 42.7 MB (42749530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fce3c175c852dcaddcf1791bc097b485356aa5ddc5ed755e6cf456d81acff239`  
		Last Modified: Sat, 26 Dec 2026 23:29:37 GMT  
		Size: 82.6 MB (82571754 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a20ad147c7e1fc70685e1c0c981cea23ef67250bbb847ae2fda41e4f868635fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3184594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd9e75ad0a0e7c91fb664b9218cde26a7baa048f35ddd88f46e0e9bfb1d42055`

```dockerfile
```

-	Layers:
	-	`sha256:d055924693783e25d2ed65ebf7e0fabec18fbc1dd5a0a795fadba48148dc5947`  
		Last Modified: Sat, 26 Dec 2026 23:29:35 GMT  
		Size: 3.2 MB (3175387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b9cf4bf787f0898813e9b1064b9101b4536d4064cbf8144993216996d089503`  
		Last Modified: Sat, 26 Dec 2026 23:29:35 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
