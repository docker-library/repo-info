## `amazoncorretto:11-jdk`

```console
$ docker pull amazoncorretto@sha256:5c88516062dd7dcee8e56e17e32d3331869dba5be13c8d789dc009eebf5f4f42
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5de8addb7098c5e670a0790b273c38bf1266a897795c67e76204f6bd23bcf3db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.2 MB (208163224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3235d86b8f883a22a8bc25e477f10a33d5d4062a174bf338d88e8651a284253`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:34 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:34 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:34 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:34 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9c0f00a25e404fb3157c18af2dccaf50886fe19bbeb60dd0b9dff41305ffead`  
		Last Modified: Wed, 09 Dec 2026 22:10:56 GMT  
		Size: 153.5 MB (153539680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:11abdd032bb61cdffc9b49fd9f4b64f561a7601a701f532e60c2a0924b5c3c95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5364764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bbaed3ce5711f2fd97e7d59b92792f7d3468a3f763e82200139c2587ec8f5112`

```dockerfile
```

-	Layers:
	-	`sha256:a246ed794e8c1942f1429ec0794c87b0e56aa0382559d5a3ad6a1da52ff7e892`  
		Last Modified: Wed, 09 Dec 2026 22:10:52 GMT  
		Size: 5.4 MB (5354278 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f78df10557c0902534691686078d82b761995c7be33ea93e45f83a096bdc324b`  
		Last Modified: Wed, 09 Dec 2026 22:10:52 GMT  
		Size: 10.5 KB (10486 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:0a80d595e8a656c5c840863bf64f8e0b629bffaa9bb7a5138e13be520f9aab60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.6 MB (205619358 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99f571ba0e382d6241135e1a8bc140dad625da263c9913a29a7e25ec632bf130`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:44 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:09:44 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:09:44 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:44 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837afd5083c5394b6e4c8f1890268b110955b80e4d06473caceb2650852dd056`  
		Last Modified: Wed, 09 Dec 2026 22:10:06 GMT  
		Size: 152.1 MB (152133071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6ea25469640c1e942f58b3ae658c0a97e72ce86716ff378d9a75b739f82bddb2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5364702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08c8c70d4f175571450f89baf93893bfa5f6120ddd3f63be0124bc17beb0ea4c`

```dockerfile
```

-	Layers:
	-	`sha256:32fd291c0162fe10b376cb7a8cb29b3adc03e20e1b8d3ac2296377e814ed59d7`  
		Last Modified: Wed, 09 Dec 2026 22:10:03 GMT  
		Size: 5.4 MB (5354088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b028d63ab35977a75ac0420d175b4582ecf979838641d1407a41948858fd210d`  
		Last Modified: Wed, 09 Dec 2026 22:10:03 GMT  
		Size: 10.6 KB (10614 bytes)  
		MIME: application/vnd.in-toto+json
