## `amazoncorretto:21-jdk`

```console
$ docker pull amazoncorretto@sha256:c828710ac1e3cb53e190151e63cc93edc82a6b2e0cd0f204d80f6fbeaf445bda
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:0c7f61013e40d4a4c38cb49749a65dd94159d72fd98b2f3186f36a5a5e5c769c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.3 MB (225306145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6502704aeff805b72150896c067177eb3e8b1971b97f06145444d7d7cb2efbd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:41 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:41 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 01:11:41 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:41 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:41 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15cf9feb50ac144f2626b3753e020beb8dc6603d1da4a9771ff338cc6d23c156`  
		Last Modified: Fri, 04 Dec 2026 01:12:04 GMT  
		Size: 170.7 MB (170740311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c6ba26a2717bcc9ef5f4c6c643d02634c42d5ea59fe2246832efab933a8ecf9b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5342641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6866316396c409d1fb33a7afe429ac0546a46687ecb1fd56749002be15227ace`

```dockerfile
```

-	Layers:
	-	`sha256:c11cad6ecf613701e3fe8e9d17473d521e8da3f2314b3a75aa83831bd7901dff`  
		Last Modified: Fri, 04 Dec 2026 01:12:01 GMT  
		Size: 5.3 MB (5331927 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a82ddace27b251d42614ad69b07653ef62290433e0298ae8fe059cae0d061ded`  
		Last Modified: Fri, 04 Dec 2026 01:12:00 GMT  
		Size: 10.7 KB (10714 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:750d4508dee4342e248fd4c0033f34e39141d408c9295cfc2de63021a660c546
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **222.5 MB (222481159 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffa1b5c225444eedfc43cf0c394290ed2f83aa93139a2e4b494b508d72623270`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:14 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:14 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 01:11:14 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:14 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:14 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e1fb90ed6ec93c5b232a829b942401482a4e198f02c3a8c66b6748c634f56af`  
		Last Modified: Fri, 04 Dec 2026 01:11:38 GMT  
		Size: 169.0 MB (169031790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:05601fb27d9b7830d24b7a0c9d463951df0dba2f1ba18381ffe3cf01cf8f0e06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5341741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fdd0d1cc8b6ab57a82e262e3c38e2e46f81363cf99f28a8a691154405a20c057`

```dockerfile
```

-	Layers:
	-	`sha256:a280fbbb14a30956f0f11d45d5726ce1214602ad46eae3fb36c340e49d74edf2`  
		Last Modified: Fri, 04 Dec 2026 01:11:34 GMT  
		Size: 5.3 MB (5330897 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:163839b3aaa0219cd3426a8e033e79ed3f678f882a76194fdce06d9e1bf190ed`  
		Last Modified: Fri, 04 Dec 2026 01:11:34 GMT  
		Size: 10.8 KB (10844 bytes)  
		MIME: application/vnd.in-toto+json
