## `amazoncorretto:25-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:8b12e94eec13c2d356a3aa04a76a55675dbdc1127390c7b6ddf4e3689edf1837
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:ec8b683c757dbd90e9725dc5d568561902bb1b16f410101a6a3cfa51c83a7d36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148527028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:013b61c75d1d2cd8ad8906c07ae10e1252127d7793782bb880f7c89c17835f63`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:43 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:43 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:29 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:29 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:29 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:29 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:29 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:68919e20c69c94f869c1fda3630cd21758dec14176dd344ef1d5a67fd50b8627`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 45.8 MB (45760057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eb91c474c9544d846f0c3e5066caf25db868430b4ddbc133157feefd1c3978f`  
		Last Modified: Thu, 17 Dec 2026 22:14:18 GMT  
		Size: 102.8 MB (102766971 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c6c0f213f366f1d75263b789b7e1279036ca601591b45fbccb23da49ea60f246
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2984402 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:881d3ffc614782b8a1d1206913a19c6d364f5b62edeca9d867a6156778fdfa21`

```dockerfile
```

-	Layers:
	-	`sha256:e9ff6d3bd1ee951f069fa7546a77923ae0246ce9ebf19d1798664ac69c287c72`  
		Last Modified: Thu, 17 Dec 2026 22:14:15 GMT  
		Size: 3.0 MB (2975449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1760b57abf52e7cd16455b6fee4661d29ce39d85450a9aa67ca0589acbd5d2ee`  
		Last Modified: Thu, 17 Dec 2026 22:14:15 GMT  
		Size: 9.0 KB (8953 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:502bda5343bd4f25d0bdfb2ee123f9f48e9be8df682555e225d8a94b9cfa51df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.8 MB (143818817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:439baa70e103c8651f67bb17ea4b93a57e04a4ce006dfde6060e2f413b9578c2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:42 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:35 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:35 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:35 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:35 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:b7a18cb321c0448e205c261cc482fc72438008c533492a02da52c4be08f13418`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 42.8 MB (42750477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f17ba770d92d3f6b273001961ca88519de4ee5f68c4de9822eed79d2e2d2551`  
		Last Modified: Thu, 17 Dec 2026 22:14:23 GMT  
		Size: 101.1 MB (101068340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:14c362e10ba6540f9a68a07a53232f7245880011933b1cdc3d477774a7dbcbe7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2983817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c02dd4227d314c4b7a3791b806f81a7fc05eb05e87ce375821c39e18a3fe858`

```dockerfile
```

-	Layers:
	-	`sha256:da49d8b9d6c15030221e4501b11427ff1bd76e132d4ed3aec42971ca60284d14`  
		Last Modified: Thu, 17 Dec 2026 22:14:20 GMT  
		Size: 3.0 MB (2974784 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4cc9b7fb9e0094b31adbf63a1fab2b0d8355f570ab421716be1c7b8567d38482`  
		Last Modified: Thu, 17 Dec 2026 22:14:20 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
