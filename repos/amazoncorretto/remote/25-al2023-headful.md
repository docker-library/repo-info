## `amazoncorretto:25-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:28916a9f0a973e980b76b4888d59f9bef8f663820a0ad575028f827a6e33dfdb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:e7dad8b7730f6dbcb75566200483fd572e84dc44439542a56e4c811ece16e9a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.1 MB (159139669 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:947b8d2babd5116105fc6c6684a816e46d23a4a02058c23bd540d0881ff34b84`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:07 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 01:12:07 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 01:12:07 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:07 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:07 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a82ec1db475e6765c15df066a6253761bb303aef9e440c2d8c5f0a954ef5269`  
		Last Modified: Fri, 04 Dec 2026 01:12:26 GMT  
		Size: 104.6 MB (104573835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f892d85482ae4846ba2031445410f17ec814d0f2f25a37df4463cea1394d0cd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5243545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22e1aadfd674b12e4244114a96b1309223feae814df9d51a9c1f807f92d3f224`

```dockerfile
```

-	Layers:
	-	`sha256:d1d68d6ca975bee2106acd5a4573892c84b104f84e001102160ed0982d93a013`  
		Last Modified: Fri, 04 Dec 2026 01:12:24 GMT  
		Size: 5.2 MB (5234122 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:74c6b8c7207a0868eb0d1a3ee5d4f1d5195c9a41eacea46d74ae7ec429e2bca9`  
		Last Modified: Fri, 04 Dec 2026 01:12:24 GMT  
		Size: 9.4 KB (9423 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:8eb08aad998ed3dad7514c350a51dad797671426ddb4f7e8179bf4cd6c8ed9d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.0 MB (156952432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1012135e28ea42541090df58348d2fc1ad084ac2ee5b70f1641a4a9934cd9774`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:52 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 01:11:52 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 01:11:52 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:52 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:52 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:52 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5244ce321b0958cc74296518e916e5e3be0be82d18f6a59e81bca74baea9807`  
		Last Modified: Fri, 04 Dec 2026 01:12:13 GMT  
		Size: 103.5 MB (103503063 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1249eed8a7d75c0870856656f7a8b11bd1d173066126b4313720cbefa00523ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5242452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1ecea4957ffd002ba6b1799104eb0ea1efb84711b30da19033f5d58107060cf`

```dockerfile
```

-	Layers:
	-	`sha256:0007392fb4810b33a66d24ab334cdb98419d6bbf8ecd7793d2aa234e0e980ff7`  
		Last Modified: Fri, 04 Dec 2026 01:12:10 GMT  
		Size: 5.2 MB (5232937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20e2dba8c702266ab02ee05145ad966bce6e00faf73ee5c9b9ca5d2bb6f4850a`  
		Last Modified: Fri, 04 Dec 2026 01:12:10 GMT  
		Size: 9.5 KB (9515 bytes)  
		MIME: application/vnd.in-toto+json
