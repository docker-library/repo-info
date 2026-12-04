## `amazoncorretto:8-jre`

```console
$ docker pull amazoncorretto@sha256:e47bb88e54eb41e93ae4ef237fa72a5b6e01ed7f0b1022547e82387d8dbf4560
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:18bba95fa1aa5b4dafdef66bbf195cc00bff232c5bf6deb68cdccc7bb81ab457
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.3 MB (109307170 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77314f95a44ebecf53625814c2ad72cb368ab4c7cfc531d09cdfff5478a6ce78`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:46 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 01:09:46 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:09:46 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd545f77ee7703cec3f1f89d0fbe6cf6573c54fea3424277abbc999ba2e8207c`  
		Last Modified: Fri, 04 Dec 2026 01:10:01 GMT  
		Size: 54.7 MB (54741336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:84a54bfa86bb7364df4564e06cfa220e95b305fd3f355c47b89bf702f253bdea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5228064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9838a35c6079b5cf10f02cf4111f5a2c2afc299c7a96480da5a8c0fcee7739e8`

```dockerfile
```

-	Layers:
	-	`sha256:137dbebf8b88c030389ea76045445745843346040aee3f263a9e989e5aaf0c6f`  
		Last Modified: Fri, 04 Dec 2026 01:09:59 GMT  
		Size: 5.2 MB (5218277 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:56dba7bbd87168899d468e25132bf8582301c8fcdc27cad7b774ef386dbf9634`  
		Last Modified: Fri, 04 Dec 2026 01:09:59 GMT  
		Size: 9.8 KB (9787 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:56b0c0e6773d414741edd8e4002e9a557daf218b49eec5659cb5631266c88862
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **107.9 MB (107928949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d874473453fcc4aa6b193066d8ca4222539725706b5f39ac9bbf37d127e02070`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:17 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 01:09:17 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:09:17 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e074f32107a53d8b6d4d6b41c3ac85ff6ef5cd698a509c0eeee1321f234d6f8b`  
		Last Modified: Fri, 04 Dec 2026 01:09:32 GMT  
		Size: 54.5 MB (54479580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7a9ff38df86ab104625d2c4f92965998abef477bb1a10ee09936a1a08e077e58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5227848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb77cd6f97f3e0001d21fca7846eb930df64767975f230c34ac1aa56a691fb37`

```dockerfile
```

-	Layers:
	-	`sha256:4ef2771a113c6daf9b3c2da14f1f14437dc3e161406bacbe7e3a558229603b5f`  
		Last Modified: Fri, 04 Dec 2026 01:09:30 GMT  
		Size: 5.2 MB (5217970 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8ab159e3f623edab6d8ee471cbcc28e0c379b8e09ba58c337eef52351266c717`  
		Last Modified: Fri, 04 Dec 2026 01:09:30 GMT  
		Size: 9.9 KB (9878 bytes)  
		MIME: application/vnd.in-toto+json
