## `amazoncorretto:25-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:139e137ea624fc22e13e389edbd778087426f1fc03b47ee42ea85e25f63ef7e7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:e1787614facc6ac2b02b833dc504ae64d5ef4b15252d577b9eac156dcc7b2332
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158495029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:230b9a29b2242dddff5e3c163d1b76caa1ffa8ad590148a3d11f25018a574f9a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:55 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:23:55 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:23:55 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:55 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:55 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf24a665f51aebf623053dfd2e0e42784c48ecbe5263d42f29ff889354eee984`  
		Last Modified: Sat, 26 Dec 2026 23:24:38 GMT  
		Size: 103.8 MB (103846876 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:46c675eb3d7854c21bc7198c73b12b4c101fbc37bec0319a036356493076e67a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5262084 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a5eebc3a498697998a45a1c3be2a2e76d7685ea398f06def8713d41817dcb97`

```dockerfile
```

-	Layers:
	-	`sha256:7c23774bd5d6225075d862ccafea34ed8e350071e77e7e5556067df95dcf8976`  
		Last Modified: Sat, 26 Dec 2026 23:24:35 GMT  
		Size: 5.3 MB (5252829 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:845ee876131bc4129878d11704000bfea6a10634ca87ccf93ed415c397973cbe`  
		Last Modified: Sat, 26 Dec 2026 23:24:35 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:cda225a1c4a19b4f546634b0b9dfa92bdd993a02e9ba5cbd3bc3f40096e6dd94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.3 MB (156267326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0cc19647ee6923ed7548fb04aadeae8590d832b6de871d74e13b2830b05fced3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:36 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:30:36 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:30:36 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:36 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0a5e80b57970bb6c723424a79ddaf5cbbfb5010fa789f8e958e44b955330e70`  
		Last Modified: Sat, 26 Dec 2026 23:31:22 GMT  
		Size: 102.8 MB (102755700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:df05507783ca39115d1fbec468754774dedcf48de6e01701bdc88e89d13867d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5260988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4200fa0ed923c7ae3ed36944c2a1cfe86c9d4f2e735f89973bbccee2c5e37b0c`

```dockerfile
```

-	Layers:
	-	`sha256:db5ea777d449450265cba4b8a6cc0334cee0d6c970c74911c2408b08e8c0653b`  
		Last Modified: Sat, 26 Dec 2026 23:31:20 GMT  
		Size: 5.3 MB (5251641 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0c4700426c8093de8d8adaefad704b783a9b91bccb382f40c293a6a83c0bcb0`  
		Last Modified: Sat, 26 Dec 2026 23:31:20 GMT  
		Size: 9.3 KB (9347 bytes)  
		MIME: application/vnd.in-toto+json
