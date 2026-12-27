## `amazoncorretto:27-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:42eff6a920aec4b81fa6ae82b848b421e400a433be363dfd026e49d6bddc5f73
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:4d1dd9d8a46af6b3b57f38bfd682c08e86e80dfe8704f12c635bdd02b24be870
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.6 MB (160611771 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b0d28763ea5ceb7d7066c9a4f82e8a818fb5d8b5c2adaa2faf4efc45c9d4c01`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:24:47 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:24:47 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:24:47 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:24:47 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:24:47 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:24:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f794ab5195370f176efe41f0b94a376cb30a5e48a30360bfa8f74be837ea6299`  
		Last Modified: Sat, 26 Dec 2026 23:25:31 GMT  
		Size: 106.0 MB (105963618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2017b13615c34013102a8b6b8a3761ce9d08c119c6995a7b6f51e9b7659ce1a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5286153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72a0accaf05e23b2cd8945e186035195ec2b495c8becb3ef8152fb98b0d0fc34`

```dockerfile
```

-	Layers:
	-	`sha256:f404824a412762a0166df5895aff20876ee1fd946018a1098f6916ad1013b348`  
		Last Modified: Sat, 26 Dec 2026 23:25:29 GMT  
		Size: 5.3 MB (5276729 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c7f55bae54d3c8c22bf889001af78c31874124d5f9dcd26273f20b464a80a6bb`  
		Last Modified: Sat, 26 Dec 2026 23:25:28 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:16e1cb67cd69bbe713b317ff08941ea043d578955487039f0c82bd345be8903e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158547486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46da580fb42333aed36d69e098cf2bd26e922a95cd3d06a1d6aa90fc3155e144`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:31:41 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:31:41 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:31:41 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:31:41 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:31:41 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:31:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:392a6c460dfa855d1b217994db1d9bf14108b1679e1f26f7c6c7fe910ceb2493`  
		Last Modified: Sat, 26 Dec 2026 23:32:26 GMT  
		Size: 105.0 MB (105035860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:fc5f1a00ac2b367b1ddae0cfe78ae642c2b17a470af931baad7c2152fb96bded
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5285056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b28eb8b4bc5a9123f40b339d5828ed240b4f8b0ac7106ab829315c79910d428`

```dockerfile
```

-	Layers:
	-	`sha256:cefb8949d0be48b7c64733b9799eb12a3c9328e2188af101ed95ba93c98830dd`  
		Last Modified: Sat, 26 Dec 2026 23:32:24 GMT  
		Size: 5.3 MB (5275540 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63dfa5531b0ca5707751b0975f26c9572f63e3d4af5a39d957cf007978fb8aae`  
		Last Modified: Sat, 26 Dec 2026 23:32:23 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
