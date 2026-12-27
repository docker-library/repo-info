## `amazoncorretto:17-jdk`

```console
$ docker pull amazoncorretto@sha256:4400e7d9153fb70c2f369b4afa427e81b67a93fe224d55da3839565de003d599
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5393aa5d6e885824eddcadb0b342f2bda2cd1edc0cf32d572094c399e0c80d48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.1 MB (212077689 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ce1d70a4113d390077f537362e50a37f4776be82c7afdac299d4b8559545d4c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:53 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:21:53 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:21:53 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:21:53 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:21:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d29f0413b14d5ae891aa38421b72ebf47e8824b1d52d440f835feea844a5731f`  
		Last Modified: Sat, 26 Dec 2026 23:22:35 GMT  
		Size: 157.4 MB (157429536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9e51f06172aa73b685505750f332c0defb02dadc452fa01496da4c403980ba19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5387975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13a5fc22bdadd97afa0648298894dcecd8a1ad67e00b796f7eba5eefcc649dc7`

```dockerfile
```

-	Layers:
	-	`sha256:45cc94b1cee9f6d3bb411474849843940d922156ef5673812a68112db6301737`  
		Last Modified: Sat, 26 Dec 2026 23:22:32 GMT  
		Size: 5.4 MB (5377259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bee697a672b990e21c3cb60c1b1af7352fe61a19f4b52bfc7277c2dd1bb01c9a`  
		Last Modified: Sat, 26 Dec 2026 23:22:32 GMT  
		Size: 10.7 KB (10716 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:549535822d1760ec7ef569a2355541fdd41c1c6b6eb6791a40d855ba18cc1bb4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.8 MB (209805159 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d8b09959a3c8894f0904e6acd89e6fb05cc09d3a90601c68213d0fa9281c82d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:28:36 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:28:36 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:28:36 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:28:36 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:28:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:28:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9399d44d5d67ed691d8a2b98b65d8d3c70f6282fcd8cc83c45f881fc5cb357b6`  
		Last Modified: Sat, 26 Dec 2026 23:29:24 GMT  
		Size: 156.3 MB (156293533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:413cd9abf6a0eb0646afb84cad4516e92eda7268d357f5edc2c29c2e081fc427
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5387068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb068bafac1d2bab1e2f0eba109c8f529b09ef6aae0b77202bc66fd674b832a3`

```dockerfile
```

-	Layers:
	-	`sha256:86a6fe40035e3c778620608cf72fc9d70e4d5e6dc01405fe4a1cae2658d26a2f`  
		Last Modified: Sat, 26 Dec 2026 23:29:21 GMT  
		Size: 5.4 MB (5376226 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08de337a76e623c182ec60b4b4718e226f72358ab63d6d984005becc92a14180`  
		Last Modified: Sat, 26 Dec 2026 23:29:21 GMT  
		Size: 10.8 KB (10842 bytes)  
		MIME: application/vnd.in-toto+json
