## `amazoncorretto:17-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:ae4c445e2b1ae47f605f36bcf581e028517f25f6f55d4599f7ae750390742479
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:99868ec9f8edd133e0510c9825b44d73c3abd23df7317f02a23a993065e3051d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.4 MB (129435047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70015ecd55bcfc7bd82ed24a65cbeee8afd1ee76bc7db2de91058e717e3d88b5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:43 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:43 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:47 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:09:47 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:09:47 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:09:47 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:09:47 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:68919e20c69c94f869c1fda3630cd21758dec14176dd344ef1d5a67fd50b8627`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 45.8 MB (45760057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3f623d802805e46fef05f4caceb2739fd7131c5486eaac7acad8c87132c3557`  
		Last Modified: Thu, 17 Dec 2026 22:10:29 GMT  
		Size: 83.7 MB (83674990 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:56102eb6c19a33229d151fc6013e123b307dc16e84b88f336ef2d0f473314b42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3184410 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:563755d599c197d0dfc2861910073f045907478908814d46bc74ccc64a4a48bd`

```dockerfile
```

-	Layers:
	-	`sha256:397e3f29905c893fb70b899bd0e7e3419c4dff37fa03446d20419247b2f92ecc`  
		Last Modified: Thu, 17 Dec 2026 22:10:27 GMT  
		Size: 3.2 MB (3175283 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c37a639aa5b4b6ab7f95374c15528e87b059e1bdedff1e07d76b2d89e8aad155`  
		Last Modified: Thu, 17 Dec 2026 22:10:27 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:dc4006637a12924a12913ff2faedc6577d58e62d2201a21efed033b58620025e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.3 MB (125321761 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc4643cd8920b151c6ffed0bc2637c11da3b9d4b09b6a1a6862e0c946a11767e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:42 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:27 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:27 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:27 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:27 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:27 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:b7a18cb321c0448e205c261cc482fc72438008c533492a02da52c4be08f13418`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 42.8 MB (42750477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e5a848267cddc8a8e323c37227fde119d52646aa17b9b014645c1162cecefdb`  
		Last Modified: Thu, 17 Dec 2026 22:12:10 GMT  
		Size: 82.6 MB (82571284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e0e6c97a27eb8bf69d8b46e26b65b0eca38471f850e7a3a0db28676257ce9bd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3183817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ca0017af0fcc62c2bd91c35ed2131d255a0db02522b980fb33062312f544b9f`

```dockerfile
```

-	Layers:
	-	`sha256:b33eabc4a8587cf39e182dc82f180b33625795df1e270c395c24a55a177dab99`  
		Last Modified: Thu, 17 Dec 2026 22:12:08 GMT  
		Size: 3.2 MB (3174610 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:80f90815af756461ecd5693b12dea4adb9b0adc1b21e01c2794e5ae13ab9cbcd`  
		Last Modified: Thu, 17 Dec 2026 22:12:08 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
