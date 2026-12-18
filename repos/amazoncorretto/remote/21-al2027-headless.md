## `amazoncorretto:21-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:8fd84d8e144663bef4c72e81edc57db3214f52c7b02f6ff60bb9b6f21774aacb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:78f1ab92b5ba8869471905839c842f6e180260396d2774790351f393c38f1739
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134196895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d15d34385c49236fe820f05f91f256b666b61da6c5f602fc9534fdf045860b8b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:43 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:43 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:33 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:33 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:33 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:33 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:33 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:68919e20c69c94f869c1fda3630cd21758dec14176dd344ef1d5a67fd50b8627`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 45.8 MB (45760057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a87368aa62df85f4fe75a4680b71dbcae8edcf75fb6148855c70ad619546d143`  
		Last Modified: Thu, 17 Dec 2026 22:13:15 GMT  
		Size: 88.4 MB (88436838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:adc330ac6c7e396dbde3e05c4ece6ba7059ed764be69463b385383676f5733ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2974464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce9eef7aa26f873c9bd05ba9b09d34a0ac7ae47fcc9a7d0187b2fc29f2f3d4fc`

```dockerfile
```

-	Layers:
	-	`sha256:2dd6b8f955607086bd2b2aa830c773a9d3a7c2958ed724f2d5aee4d585f9ca97`  
		Last Modified: Thu, 17 Dec 2026 22:13:12 GMT  
		Size: 3.0 MB (2965508 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5c0034d581e09d1260ef33c0eae49bb6610251506de95eac428b7e3c2de26e2d`  
		Last Modified: Thu, 17 Dec 2026 22:13:12 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:d111901202c077cc63e7397ded18c5f8f73093830efc2fbc51f50594b482fd2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.7 MB (129748517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2739d915bb0d5ea93616294e007739be9a8d0f61506cb9257f7aae0471b8e94c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:42 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:39 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:39 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:39 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:39 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:39 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:b7a18cb321c0448e205c261cc482fc72438008c533492a02da52c4be08f13418`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 42.8 MB (42750477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8673a01b08a323c0e8079641961e613f1cd38eb4c9cb443f216d97ec53cdece2`  
		Last Modified: Thu, 17 Dec 2026 22:13:22 GMT  
		Size: 87.0 MB (86998040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:694375b92699a1de76e3e9c7bfee7927f89d3b911d866dddced6e1f85b20eeba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2973870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d19da36774b828d8dbfbaefc19949dd8acb286a3c7fd6306fdd4d4b0c08589ab`

```dockerfile
```

-	Layers:
	-	`sha256:acff996c03984b21a1f01f32ca99a0c9af52956d4d009f26999999e0944a22fa`  
		Last Modified: Thu, 17 Dec 2026 22:13:20 GMT  
		Size: 3.0 MB (2964834 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6fe37a6d21de696c12ab6d57907006a3e12cb6e71d0c5c8961d1850c0c65371f`  
		Last Modified: Thu, 17 Dec 2026 22:13:19 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
