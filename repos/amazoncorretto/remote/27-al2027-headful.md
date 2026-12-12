## `amazoncorretto:27-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:c3f6e1e2438bf19e0a70794c95b3c65c4ddf181c5593dc752effa8df0a1dafa3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:f4bc590290eb53cbf7e9cb96b9e550475c5264219fbd66dd73e4bfe4161df1aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.9 MB (151926340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85bc0da0009fafdd874ab83fcb53109d344047fd0ec7b55bea90b70b7c22a401`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:26 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:11:26 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:11:26 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:26 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:26 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d417878d53a304401c9c73035371c7a0f7c40081d0b7430be4c9e99409e2f9`  
		Last Modified: Sat, 12 Dec 2026 00:11:45 GMT  
		Size: 106.2 MB (106161475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7757cb8acf057d5e4cdce879c2c66d7db614066d3a1966afaf98c99146c41253
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3169982 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87636193355713a982ebf34fd2ce31bab6e52ff2295eac10f8d47a5254462571`

```dockerfile
```

-	Layers:
	-	`sha256:f2e9c3b7743770b59de22d1ee52372bf72a66e5f0b19318c35ab95402111dd55`  
		Last Modified: Sat, 12 Dec 2026 00:11:42 GMT  
		Size: 3.2 MB (3160859 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5e22ea0f9def59711e94974b27d29ce6d0abaa7aa2f69d174463ac90de78a789`  
		Last Modified: Sat, 12 Dec 2026 00:11:42 GMT  
		Size: 9.1 KB (9123 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:96ea50f66a84e976928200c90a2b5163fd9f027e9187bbeca0d739f8723b415b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.2 MB (147210039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3789f18d382bb0ecb102d7d1d009f93cf4d36c39824192e6e9642030c2d4e362`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:55 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:12:25 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:12:25 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:12:25 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:12:25 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:12:25 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:12:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e72fd3c745f31179bb39ec2e7cf367b6e0a60604f99f47b8afe2f92338e190c`  
		Last Modified: Sat, 12 Dec 2026 00:12:43 GMT  
		Size: 104.5 MB (104463535 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:59ec69ca112e7326ebc373b21de3f529616f0fed980bb3dd9517d37e56383a1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3169396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aafbd5c10da6739ad41ea74a7bbda428ec70c8dee4d5f0c1ed99246c5729950`

```dockerfile
```

-	Layers:
	-	`sha256:116eb88c43bfd270bc5ebc192d2906055b76c85a750bcd77735aadba6444af05`  
		Last Modified: Sat, 12 Dec 2026 00:12:41 GMT  
		Size: 3.2 MB (3160193 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:edfdf606fafb82518f0a35003ed46e8e2a2601528c43a6df7b27fc0a53ddc216`  
		Last Modified: Sat, 12 Dec 2026 00:12:41 GMT  
		Size: 9.2 KB (9203 bytes)  
		MIME: application/vnd.in-toto+json
