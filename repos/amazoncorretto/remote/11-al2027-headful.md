## `amazoncorretto:11-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:c35a3ae4884c15b0dc720350cb48d95f2b26add03e766bdcb6ada11ddaaa30bc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:91d14fde0f536fd1402db1096edb5195c334021c325f5aa6bebb369baf8088f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122938533 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5512c5beb3256588ee22429e87e6cb3b0adc8ecb562f5cc0e51288c7e78bca06`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:04 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:04 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:29 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:21:29 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:21:29 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:21:29 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:9888c9cbdd96cc6ce836d99dd5b116d61a59b19b9461c38d27c9aae862c6f804`  
		Last Modified: Sat, 26 Dec 2026 23:05:15 GMT  
		Size: 45.8 MB (45758768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:228ac8870d9ab784e7e826d5552e0b6fac681dae6cec79d169ca415e09055a04`  
		Last Modified: Sat, 26 Dec 2026 23:22:08 GMT  
		Size: 77.2 MB (77179765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:549526a3cc002aea436ab95d7e5d9e2495ef647a0edd80ab1b15ac24f162fc4f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3198145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8026c343251ae48bb1c32606ebf136cff63311bd0db8fcb475c9e67d264de18d`

```dockerfile
```

-	Layers:
	-	`sha256:ee65361fa92d2833ea00a513c3c68b4c1d69928cde27c0e620ea8902ddfe3ace`  
		Last Modified: Sat, 26 Dec 2026 23:22:06 GMT  
		Size: 3.2 MB (3189160 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:74782f91b5175c1ec6a6a2466489e1b3a7e24f08f6f5a5fac02e570588c93e0e`  
		Last Modified: Sat, 26 Dec 2026 23:22:06 GMT  
		Size: 9.0 KB (8985 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f617a1fe3bcca1c366ac97a4b6e2a4afbb6a260b9ba6d216f0287f72e076b10b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.6 MB (118623270 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42dc3c51b3a3f50016de4461b46a1a073f9818ba9bd6e1ca7a7e9665058fbec8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:54 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:27:54 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:27:54 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:27:54 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:f7f2a8e07b6405bd2c2f71ae4672bc0e3b3838cb1f1f3b330eca4d53568d7acd`  
		Last Modified: Sat, 26 Dec 2026 23:07:23 GMT  
		Size: 42.7 MB (42749530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8743b67822a19dad806631bd731e9a034834e9f23bd4e7afa728b2500b05598`  
		Last Modified: Sat, 26 Dec 2026 23:28:35 GMT  
		Size: 75.9 MB (75873740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ca6c01dcebfad1d7cdda6a074a855658b92d01e71b5bac5b5ffb9f934180ac79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3198380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dfb0c6aa6b6c3b8bb47822b5d9a21aaa41e86715216fdf068c136c0b7f9af8a0`

```dockerfile
```

-	Layers:
	-	`sha256:21d682e25458e7ec8ea5fe4e9e5a46a64ede46f799288d3135a0762f739716e0`  
		Last Modified: Sat, 26 Dec 2026 23:28:33 GMT  
		Size: 3.2 MB (3189316 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95602ae489bcf5a68a2bdac7bbf3f46e1f1cfe3643e7dc3934d1e9fbf25b2e4c`  
		Last Modified: Sat, 26 Dec 2026 23:28:33 GMT  
		Size: 9.1 KB (9064 bytes)  
		MIME: application/vnd.in-toto+json
