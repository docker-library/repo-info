## `maven:3-amazoncorretto-25-alpine`

```console
$ docker pull maven@sha256:d818b96500f9b6ea79408d453ad58fe7d3756dc30e0461631bf2e2b16ad75ef5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-alpine` - linux; amd64

```console
$ docker pull maven@sha256:cff24b1d1d362f855244c586180cdee59c0685b880833c781df5853863bff1ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.0 MB (196969269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a17d262a15a52e91106799c4f73663a2d47982f1535edcb22b7c208c2dd57d39`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:34:56 GMT
ARG version=25.0.5.1.2
# Tue, 17 Nov 2026 21:34:56 GMT
# ARGS: version=25.0.5.1.2
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-25=$version-r0 &&     rm -rf /usr/lib/jvm/java-25-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:34:56 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:34:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:34:56 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 02 Dec 2026 08:38:01 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 02 Dec 2026 08:38:01 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:38:01 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:01 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:01 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:38:01 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:38:01 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:38:01 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:38:01 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:38:01 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:38:01 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:38:01 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:38:01 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4700543510a61f921876f15fb15d33a2e42174d5e3c8d6271af05d6ea1833073`  
		Last Modified: Tue, 17 Nov 2026 21:35:15 GMT  
		Size: 181.5 MB (181545560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77dc0d55e7ddfaebf1c8b368ea1a35f081d520c67ae7c18d42b3840fd195ad54`  
		Last Modified: Wed, 02 Dec 2026 08:38:09 GMT  
		Size: 2.2 MB (2217756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff7ece9a8179b83428485fb6ec8f7eb14c7e3929b1eb88e0e98bc889ad68c07d`  
		Last Modified: Wed, 02 Dec 2026 08:38:09 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c8ea9a0083f48dbe73cb9ad6c8bec685e7c1a499868b622dba97fb53b4391ee`  
		Last Modified: Wed, 02 Dec 2026 08:38:09 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3e90221765af9bfa6ab18df161e3014c134ad581563c4e961c5e20854ee8ec0`  
		Last Modified: Wed, 02 Dec 2026 08:38:09 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:30808348d9da2f8f35b6feb92a59a71b3678b1d60783006719a2a1aaf18b63fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **750.7 KB (750701 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb0a1b87e034816a2253b2ecae83ecb7e71c363b02c767def9c5f1adae53c889`

```dockerfile
```

-	Layers:
	-	`sha256:835322a73181422164f9297f9c00a279191651af8ebc2eb46313ce2138311ffd`  
		Last Modified: Wed, 02 Dec 2026 08:38:09 GMT  
		Size: 736.2 KB (736173 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2211b586437b5ca2fcf98f0a30995a4c1e40f2c1e01b76ddd8f2dc53cfff3c2`  
		Last Modified: Wed, 02 Dec 2026 08:38:09 GMT  
		Size: 14.5 KB (14528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:f186c516150babfb219035e3986e7655444dacdd1d4986b0bcdbe5982703cf07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194903330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc2aba2ffb1815e029acbd9f4fe2c512a060ac71f531c5e3e9259170bab12778`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:34:55 GMT
ARG version=25.0.5.1.2
# Tue, 17 Nov 2026 21:34:55 GMT
# ARGS: version=25.0.5.1.2
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-25=$version-r0 &&     rm -rf /usr/lib/jvm/java-25-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:34:55 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:34:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:34:55 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 02 Dec 2026 08:43:24 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 02 Dec 2026 08:43:24 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:43:24 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:43:24 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:43:24 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:43:24 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:43:24 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:43:24 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:43:24 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:43:24 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:43:24 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:43:24 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:43:24 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee16bb05063a1144fb2c65be130f34675a6a95bd089db06bda0b10a16d1dd65c`  
		Last Modified: Tue, 17 Nov 2026 21:35:18 GMT  
		Size: 179.1 MB (179103832 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74842d98020ef09c3a96d6186ffc2b2cf4c35c6d70743ec3d6689a484f007023`  
		Last Modified: Wed, 02 Dec 2026 08:43:32 GMT  
		Size: 2.3 MB (2256619 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03ddb12a241db9c7062c45dceebdd0ab708b5e2fd55fa878a041edc39aaf24fb`  
		Last Modified: Wed, 02 Dec 2026 08:43:32 GMT  
		Size: 9.4 MB (9351279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5393a92ef92206e116fd49cef34a290f710e257e59375f857d27d4a567e53b2`  
		Last Modified: Wed, 02 Dec 2026 08:43:32 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb57e0ea3b8aa37d08bcd7f427dfc10872a20df6d6ff71a375b20c66fa513e99`  
		Last Modified: Wed, 02 Dec 2026 08:43:32 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:347ed43cc5568edd9ff855a1001a5c0cd0490ff08af150a919166de998524957
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **749.6 KB (749588 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae4a0d9ad6ccf128efa11203d89561439835ac2b6ee004f0927c3b5bb149950d`

```dockerfile
```

-	Layers:
	-	`sha256:4ba5674b5b0b18c4beff62a13940e54e674de45ba779e51d36eca8faf68b223a`  
		Last Modified: Wed, 02 Dec 2026 08:43:32 GMT  
		Size: 734.9 KB (734927 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc01c9f31259da0ec887e4c97cac125ca2342467dc410bcc91d06c0e4298bcd4`  
		Last Modified: Wed, 02 Dec 2026 08:43:32 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
