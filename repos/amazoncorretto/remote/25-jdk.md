## `amazoncorretto:25-jdk`

```console
$ docker pull amazoncorretto@sha256:ca5000ff757faaa44748b4fa89df65c62b97a1cc0ed98e56b39b6e1eda9d8abe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:4a487d5a2bc71927bc7cd5ea1a80e121cc6a32aa91d43527650a2d8627ae4f53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.2 MB (244213750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3c8969e0d26dc6ca8de1f28b6f813a81689b5568072fedb6d725224457f7826`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:42 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:42 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:42 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:42 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:42 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b378a50c339ecd6a22d903ca02f3bf37cf184f5ec5dea3e4452fe086ad8e9cfb`  
		Last Modified: Fri, 04 Dec 2026 03:12:06 GMT  
		Size: 189.6 MB (189647916 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9ee53f43f5541cfbe72068f04d3e51483d26f54312ef2f39d2fbf3f60b671a52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5354190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4729d261d62b376874d3874275ca48c0bc2b544fdb652276b54a4da4c8b90bf`

```dockerfile
```

-	Layers:
	-	`sha256:e6dbecd02deb9f0567cd55f4252ea4a206d294bde1d86d2a0e90e985f1526eb7`  
		Last Modified: Fri, 04 Dec 2026 03:12:02 GMT  
		Size: 5.3 MB (5343484 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62402e1f9332fa3bda4703b1edfff231caaac1d3c0e5d672afbaf26816f999fc`  
		Last Modified: Fri, 04 Dec 2026 03:12:02 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:46b1203d3e0160c08cd7bdf1826f62d6228a0cfa66c011443c5b42d366b975a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 MB (240984542 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3bd85c363526ae0150f624f644540d96296fd5880f5e9dc21986a0d27c41625d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:35 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:35 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:35 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:35 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9decd77b08a84c56021003f17d362fe6278c1f39424afdcfa64754a9963c63c`  
		Last Modified: Fri, 04 Dec 2026 03:12:00 GMT  
		Size: 187.5 MB (187535173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c951d80f0c1f6e1ae51f00c30ed82e2d9a4c401aefaf0954bdbdfc4837e1c825
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5353299 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14b8f0aa954942a8527ef44e07aa0fba9912e4808da88f839fd43d8b81654c91`

```dockerfile
```

-	Layers:
	-	`sha256:af4851c1d19ff3606354bc5501e77190de6bae9131f21d619e75658d11c4c834`  
		Last Modified: Fri, 04 Dec 2026 03:11:56 GMT  
		Size: 5.3 MB (5342465 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b169eb1b1cfe7d7a392c59694cf719aa403bd296418aeded86b4b60cb9fbdfa5`  
		Last Modified: Fri, 04 Dec 2026 03:11:56 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
