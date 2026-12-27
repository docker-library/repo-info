## `amazoncorretto:25-jdk`

```console
$ docker pull amazoncorretto@sha256:6b8f2610069582f5557c131bb2bfd43054340ebdba96057fab5fbd07b20e6bcc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:2f26c67e52a2ca40d07092c812447fa82c4b10d2812084f22c47d83c8410a8f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.3 MB (244296183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63d6ccdf1f2463bcbc45a16dbee87f334f9f3a71e9d9b542190c8c00f914277e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:53 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:23:53 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:23:53 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:53 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aae8c12e1210459e8b37297d885009c028da05ebe33b75062e49a61f2f986af9`  
		Last Modified: Sat, 26 Dec 2026 23:24:37 GMT  
		Size: 189.6 MB (189648030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:82121f0c04cb833f626e9b9cf3484f9f79f462cdea13289c2c812138667ea21b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401942 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac6216acd5a69d8909304bb8c6b2b201965a2e931ae7645d77b1c4433fbf3d68`

```dockerfile
```

-	Layers:
	-	`sha256:9c7da7e806c6bcf6cedc0baa6eda05c59a06f5b1f9eafcfa15bbe013f45dbf51`  
		Last Modified: Sat, 26 Dec 2026 23:24:34 GMT  
		Size: 5.4 MB (5391236 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:199f4e40386a62c811f62607bf2083183ca84b2503d101084a3a7b6972cad4a9`  
		Last Modified: Sat, 26 Dec 2026 23:24:33 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:98870e867f3892baa1f53488317b3e8807a7426ef9379b27fcf3ccc08f69bf7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 MB (241047815 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8030f2ec867dfb16b21b98334636047c9735fbc517592587d7a3b777aad06442`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:35 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:30:35 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:30:35 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:35 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f04510587286cbc36765bb67cf6a534757ae03aa852bc0e771b12a75620649f3`  
		Last Modified: Sat, 26 Dec 2026 23:31:24 GMT  
		Size: 187.5 MB (187536189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:11416529adbfea17c9f1ae21b6819fb9c5fac9b84e88002efa72c88f82fc8267
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36f79484346e7810561def040e8585160d230599d816ea22382c932f8fbbc156`

```dockerfile
```

-	Layers:
	-	`sha256:5f465532528680a49857db743ca0d1f84e9cd297e7cbbf2378b4aaca7dcd3f60`  
		Last Modified: Sat, 26 Dec 2026 23:31:21 GMT  
		Size: 5.4 MB (5390217 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fedc8444a7b7b204aac504ed0c19405a2efd01eadc9c8567e103d1c295312a12`  
		Last Modified: Sat, 26 Dec 2026 23:31:20 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
