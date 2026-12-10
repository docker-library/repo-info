## `amazoncorretto:11-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:c00e3c2a179eb1508a32aa3d0bd341eba0b7c3f04382fb04e505e8672dd8a01a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:82b79e7299aae157003e0d12080d53dd46dab13ebd14023e3310d7f2eeb89527
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.6 MB (224632882 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11e4e4b0b4d6c7a7e72d223de6af2722b633bf76e3659f891d874445c13e1cf9`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:38 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:38 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:38 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:10:38 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1bb2785a76babd84a973d09e69c1142771b4d4c1f34d3db15bc705e967d3dc4`  
		Last Modified: Wed, 09 Dec 2026 22:11:01 GMT  
		Size: 161.7 MB (161694328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:574e7f552227d4f2a54e37bfd7f508f88078a3bbe146f3d19aeac2a4a7482512
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6004671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4cad457e12af9718fab00ac184627d58f70c460c53f64eae315e397c82462bcf`

```dockerfile
```

-	Layers:
	-	`sha256:7c240d70e5121652dedc2d1f8b76c33b29477cdb3bde20ec816b7619345facbb`  
		Last Modified: Wed, 09 Dec 2026 22:10:58 GMT  
		Size: 6.0 MB (5995223 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cf1e74a5b852a3ef8849872fca031ea9eb83293ad93aa7b1108cc123374b21c8`  
		Last Modified: Wed, 09 Dec 2026 22:10:57 GMT  
		Size: 9.4 KB (9448 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:d3e1b858eef55efe0ab96ba9df43e9d7b3f9ce5ece995d05bec73065eb591c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.6 MB (216566168 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1fc47b07e9e90307e97137ad38b94e6d8ad5e1d3e5967593bb95f87f1ebddb48`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:30 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:30 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:30 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:10:30 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:541f1ea6d4b9cfc765735ed7e8eb2e40cc26d6560ea4502af32966c6777082e1`  
		Last Modified: Wed, 09 Dec 2026 22:10:51 GMT  
		Size: 151.8 MB (151778688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e6694b6da41b80ca517d708cbe54deaa42b4abb8e9dbd22bb55e160d3b112ca8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5797465 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f4a707e485bdfaef00fbad683786bbbf868485005d53c5f34832a2578966ad3`

```dockerfile
```

-	Layers:
	-	`sha256:f69ca48d739f1ac12616f436be61a5c86d9625a388e4584aa11b379f6bbed944`  
		Last Modified: Wed, 09 Dec 2026 22:10:48 GMT  
		Size: 5.8 MB (5787937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e2fb4b5089043849cb15782a1a69a4acebf6e4e8c35ea2eb55c77ffb956bdc53`  
		Last Modified: Wed, 09 Dec 2026 22:10:48 GMT  
		Size: 9.5 KB (9528 bytes)  
		MIME: application/vnd.in-toto+json
