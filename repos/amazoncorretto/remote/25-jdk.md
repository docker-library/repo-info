## `amazoncorretto:25-jdk`

```console
$ docker pull amazoncorretto@sha256:324cf738c3f43ed5131f46b55c74c802894f52f915523a7c672efb1e419e30c6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:7fa67318e5625b0aa99cffdef375bf2d70408dec6439ebb5715dc274406f951e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.3 MB (244271793 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e74714d17efebc20fa36b4656b2f6078ae43da122ff3fdd81e99fbce91558631`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:41 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:24:41 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:24:41 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:41 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:41 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c48fc54c6ef41c3b437afa4a01b50514871ac39cfc48673b7b0d7efc9313fa1d`  
		Last Modified: Wed, 16 Dec 2026 03:25:33 GMT  
		Size: 189.6 MB (189647902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5c6ff99522deaa6d7b80432379338a2c0fb61da8d209875b1fb151f8c8f9c16c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401940 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48c508a3e398a9a109064e78c2cca7ac1d7e9b4ff309bcb234d31c60526bca69`

```dockerfile
```

-	Layers:
	-	`sha256:8cc299c37276d69cb0ac2fe85728da94d97fc732d3e77e600fc817b21c209a30`  
		Last Modified: Wed, 16 Dec 2026 03:25:29 GMT  
		Size: 5.4 MB (5391234 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c7a0257ca664ac82e4a36e3c7eccccd0d02b149f37ebe207588d19fbd8fd4b7f`  
		Last Modified: Wed, 16 Dec 2026 03:25:29 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:6b7fa32700e41a51aabd105a6ea8388ff6f13eae34a9389858820de504fd2f88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 MB (241023006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5d53c52cfeccbefa15a80386d5b88387ebd37f5970cffc1aeb8eff68fcd6975`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:53:09 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:53:09 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:53:09 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:53:09 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:53:09 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:53:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3be8a58dcf13deaab799ae0c9f2592e4ea1e5b56da16c9b489ef164bfb51054`  
		Last Modified: Wed, 16 Dec 2026 03:54:02 GMT  
		Size: 187.5 MB (187535212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:715775a51cb5fdf0f1584da4d1d3a934d105983c53809d0773eab00fcd5417fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aaa15c61acfef428490b0a67281192098c68904c405ce2b7809f9bc7e4c3d32`

```dockerfile
```

-	Layers:
	-	`sha256:ed11c38f7457fda78baf24dcf551bcfad338413ea6db433c84e12b1cca39c7f9`  
		Last Modified: Wed, 16 Dec 2026 03:53:58 GMT  
		Size: 5.4 MB (5390215 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dcd56aca8852795544939a02ce7376cf56bb284eac4ddd1e7b7461b735407b25`  
		Last Modified: Wed, 16 Dec 2026 03:53:58 GMT  
		Size: 10.8 KB (10833 bytes)  
		MIME: application/vnd.in-toto+json
