## `maven:3-amazoncorretto-8-alpine`

```console
$ docker pull maven@sha256:dcef96e3d17bac0c67ebd1bdb7b0a3c922744f326b1f3de5aff520477789ea21
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-alpine` - linux; amd64

```console
$ docker pull maven@sha256:4082495286b20ee0a5ff5909f35e8b45ef2a34d73bf5cd889f4b518bdacac9e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.3 MB (116283539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf7c831e5a753707315b417d632a7c7242244175316e3166063ff0b0adb0ef72`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 18 Nov 2026 02:45:56 GMT
ARG version=8.514.01.1
# Wed, 18 Nov 2026 02:45:56 GMT
# ARGS: version=8.514.01.1
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-8=$version-r0 &&     rm -rf /usr/lib/jvm/java-8-amazon-corretto/lib/src.zip # buildkit
# Wed, 18 Nov 2026 02:45:56 GMT
ENV LANG=C.UTF-8
# Wed, 18 Nov 2026 02:45:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Wed, 18 Nov 2026 02:45:56 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 16 Dec 2026 06:16:38 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 16 Dec 2026 06:16:38 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:16:38 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:38 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:38 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:16:38 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:16:38 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:16:38 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:16:38 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:16:38 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:16:38 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:16:38 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:16:38 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e3f050ef40c7b21f48d5ed39a54ecaccebb123b035cd70b56ce187377a3618e`  
		Last Modified: Wed, 18 Nov 2026 02:46:10 GMT  
		Size: 100.9 MB (100871929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf8aae083de8abaa304ea39974cc81dddda1962f0b26909e61f906b9f52a8e06`  
		Last Modified: Wed, 16 Dec 2026 06:17:08 GMT  
		Size: 2.2 MB (2205638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7979990aa0d2ac80d2a040612b398858c1cb8803c99225bdfc105d286f0fff78`  
		Last Modified: Wed, 16 Dec 2026 06:17:08 GMT  
		Size: 9.4 MB (9351295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da4c98c5cdd004bbecb58eff00552bde854a738cf332a7b2825e459fba51dcf`  
		Last Modified: Wed, 16 Dec 2026 06:17:08 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21e594cc9e12fdd168740e9a599b85dec00e11f6e86ba3c6a9130795a8cc6584`  
		Last Modified: Wed, 16 Dec 2026 06:17:08 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:e0724cf063acb1c5700992b1cc2138f02e4426e6b582f8a8bddd8bbd36bfd49a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **464.0 KB (464037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a279bfc1a4040333310242f139c69efb48824fdecf9c9a80daa8f94efc7c758`

```dockerfile
```

-	Layers:
	-	`sha256:2f8c53e6a36863b28e98fd568aec52c662aab2433e383a84e68cf3f60955f44a`  
		Last Modified: Wed, 16 Dec 2026 06:17:08 GMT  
		Size: 449.5 KB (449522 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63614fed1e609131f47a16a6cdc6a190aa25b1d009aef012b785e22ac65b50a2`  
		Last Modified: Wed, 16 Dec 2026 06:17:08 GMT  
		Size: 14.5 KB (14515 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:78cb3c1397a7360af996faa572e291b483b50ea8908e98c1e67b1464b5cbf312
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116487408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:502b7a731c793082c02e13c4089f6cfc303c4ef89567f37e765a833cf74cf07c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 18 Nov 2026 02:46:06 GMT
ARG version=8.514.01.1
# Wed, 18 Nov 2026 02:46:06 GMT
# ARGS: version=8.514.01.1
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-8=$version-r0 &&     rm -rf /usr/lib/jvm/java-8-amazon-corretto/lib/src.zip # buildkit
# Wed, 18 Nov 2026 02:46:06 GMT
ENV LANG=C.UTF-8
# Wed, 18 Nov 2026 02:46:06 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Wed, 18 Nov 2026 02:46:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 16 Dec 2026 06:17:01 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 16 Dec 2026 06:17:01 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:17:01 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:01 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:01 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:17:01 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:17:01 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:17:01 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:17:01 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:17:01 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:17:01 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:17:01 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:17:01 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e576624f05eb0f2521d62afbbdc2eb858a5cb3be712a470ca788f21e74350b0`  
		Last Modified: Wed, 18 Nov 2026 02:46:21 GMT  
		Size: 100.7 MB (100699676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd2c53d8d83cd0160bbeaa2d5979ceee11b01d18c88289511be07db0f6711aca`  
		Last Modified: Wed, 16 Dec 2026 06:17:35 GMT  
		Size: 2.2 MB (2244850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d72ee25f79ba9806680267fa84ca252b348d2b7fd82fa647823381307ac76119`  
		Last Modified: Wed, 16 Dec 2026 06:17:35 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52281b7762cd42734752fa1bcc126cddd61f9e0b3662353975ba042434165710`  
		Last Modified: Wed, 16 Dec 2026 06:17:35 GMT  
		Size: 853.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a2d6d89e05f79e8efedf200a7ce922d91fa453ad0b4af4844872c8fae376a0f`  
		Last Modified: Wed, 16 Dec 2026 06:17:35 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:0705d230784af2bd7ad8ad00f00e5d0a5ced0f30f6258914edb480b8d0a8fd03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **463.7 KB (463673 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0f5143aea811ce7aed8f531b391907d0fcd2cdaf1b000febe22558f54547cdd`

```dockerfile
```

-	Layers:
	-	`sha256:a36f8c64e68a24954e776fdaf92f175c3fc0ccd35073d746d7256814d8c76b18`  
		Last Modified: Wed, 16 Dec 2026 06:17:35 GMT  
		Size: 449.0 KB (449025 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15d8a6ef2f462dbb7f2fa0fa6d0749d81215bf3843657f21f6f48fe8fb4d9e54`  
		Last Modified: Wed, 16 Dec 2026 06:17:35 GMT  
		Size: 14.6 KB (14648 bytes)  
		MIME: application/vnd.in-toto+json
