## `amazoncorretto:17-jdk`

```console
$ docker pull amazoncorretto@sha256:b28817adbb19d0629b7a6e9117359f4265cf3e495533ee70b5a1863a328cb418
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:ee4ae7d95396c4d68661b9d21aa48192fe9b45da5a0d3dd4db1cc7fc6dde5a34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.1 MB (212052893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71959d02e84f086467cee741ddf222e76f7130f901e885a7852d7cc6013c32a2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:44 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:44 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:09:44 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:09:44 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:44 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df1cc985549ff5e7a76f8c10760d2536c423a2cde091612c892ed3b18d6a3a99`  
		Last Modified: Sat, 12 Dec 2026 00:10:06 GMT  
		Size: 157.4 MB (157429002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1381181dba6f080e2c39b4d1bda00255f9d26a758c9ad45dbaf78105c9b2fc87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5340303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0608b53090e0d74520baf4a6f7910cf4558da6801069e703715779517bb114bc`

```dockerfile
```

-	Layers:
	-	`sha256:89152accff36aed80290227ea81015bad19c6074079cba8e8d9b830215c66075`  
		Last Modified: Sat, 12 Dec 2026 00:10:03 GMT  
		Size: 5.3 MB (5329587 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f2d8876edc41b7fb15554513730f73f9c723ba758c3c5efff524bf4090d93913`  
		Last Modified: Sat, 12 Dec 2026 00:10:02 GMT  
		Size: 10.7 KB (10716 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:dfb77b362118c1952d0b98788c5598b9e93bd82acb786ab9a7e9baff5dfbb849
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.8 MB (209780612 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38f7c33db440b305e971fe0ceb064d8e69312dfdd8bd1618982acabc136ff26d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:35 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:35 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:35 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:35 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:35 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f173f0db59c2dad8f1f47bdbcb6171e8f58cf634f9c04e93a57ec956f0c35fb`  
		Last Modified: Sat, 12 Dec 2026 00:10:56 GMT  
		Size: 156.3 MB (156292818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3128fa3e01c2adaaed84f825fb7d463ba15bc302d330ca78c225661ccd8b59f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5339397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:409a51ba62a67365ec2d14ec1e1610d29e6fb59a155cc0b9cbafe28b683eb1a0`

```dockerfile
```

-	Layers:
	-	`sha256:eb01c5f2602491164e910f762798807bc33f01740aeaab67e0b510dff8185a05`  
		Last Modified: Sat, 12 Dec 2026 00:10:53 GMT  
		Size: 5.3 MB (5328554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed1f8bc75b5b9bbe8d961a41244d6e58639f37d098ce0dba3e188a402f88fa93`  
		Last Modified: Sat, 12 Dec 2026 00:10:53 GMT  
		Size: 10.8 KB (10843 bytes)  
		MIME: application/vnd.in-toto+json
