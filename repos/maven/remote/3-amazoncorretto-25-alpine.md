## `maven:3-amazoncorretto-25-alpine`

```console
$ docker pull maven@sha256:c4c4ee99e4393776798a363220cc1b5eb4168fb39b15a40733e9c088ef04562c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-alpine` - linux; amd64

```console
$ docker pull maven@sha256:6399d5777adea81079a033179e74db88f458d2ab36f209004e31771ad2176691
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.0 MB (196969243 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5c62d0bbe23daeba28add5d7f272ca15a920f5e219ea9da77d79b96f0ae3265`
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
# Wed, 16 Dec 2026 06:15:29 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 16 Dec 2026 06:15:29 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:15:29 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:29 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:29 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:15:29 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:15:29 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:15:29 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:15:29 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:15:29 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:15:29 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:15:29 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:15:29 GMT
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
	-	`sha256:b265404cd2dcb28020854e58b8f85b2d4dcc74c433081b6df80544dea8ccab1a`  
		Last Modified: Wed, 16 Dec 2026 06:16:02 GMT  
		Size: 2.2 MB (2217726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a20922157319b6a195d30299594eb0abaecfab9dc5155809234d10ae5fc0c72`  
		Last Modified: Wed, 16 Dec 2026 06:16:03 GMT  
		Size: 9.4 MB (9351279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e9cb990030452637e66e75d2bdc58547605c11f9354b16da0c7e6e52b5bed70`  
		Last Modified: Wed, 16 Dec 2026 06:16:02 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cf5f6a2020463773c1baa54dd30f386b7ef9d151aa11302c6586725d5e73072`  
		Last Modified: Wed, 16 Dec 2026 06:16:02 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:4c16251af388ea1d3c9abc84b957df6a54e2071569e67265f8fb04dbe919ee77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **801.4 KB (801429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4669fdbbf51a52fc97bca285ed0a3c1c4498becaf6e1621862906a95d5216f86`

```dockerfile
```

-	Layers:
	-	`sha256:38323186902b5de61ac8e19ec9208496cef5dd2e7999f3f0044ad2f19e85645e`  
		Last Modified: Wed, 16 Dec 2026 06:16:02 GMT  
		Size: 786.9 KB (786902 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ec9d8c1bfa61376f8a4d774b88da119c2b6172fa10bd9369397b9d2ff84edfbd`  
		Last Modified: Wed, 16 Dec 2026 06:16:02 GMT  
		Size: 14.5 KB (14527 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:8088b7fd8cd94f9003ede253682798da6f4e922e21e3c4845c7b308bfaf39556
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194903337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d35ffdf56b6decfb4fdb84eadf454588f4eecef33e556ec526ca26ed8a6f3f1`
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
# Wed, 16 Dec 2026 06:16:03 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 16 Dec 2026 06:16:04 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:16:04 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:04 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:04 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:16:04 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:16:04 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:16:04 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:16:04 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:16:04 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:16:04 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:16:04 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:16:04 GMT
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
	-	`sha256:99c20f4ec539e96516770f3b18094c5ced6ccb5f4f407c7892c9bdb080fb9a7c`  
		Last Modified: Wed, 16 Dec 2026 06:16:36 GMT  
		Size: 2.3 MB (2256621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:347eb3f0e56071b115ce0f578b4f5feaf853d3c3b462820c1daafe22ca04423a`  
		Last Modified: Wed, 16 Dec 2026 06:16:36 GMT  
		Size: 9.4 MB (9351281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b1c2acbab0da14d985aad3c4f94e7b954179a99d2cca76f3f44650fbc909d0`  
		Last Modified: Wed, 16 Dec 2026 06:16:36 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:566e83738dfc9c05257faa17e5bb37969fe86d686bff7b6e15f941d2730fe8a3`  
		Last Modified: Wed, 16 Dec 2026 06:16:36 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:ae53611c27bc19c144c8d0d981ccbdccc1d236ad3b352b4e67b747a04cd6e2c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **800.4 KB (800359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d414ccea248b2a40ff33ac5f16ae70d83f6ddbc2bc9828314f667c5e97bca102`

```dockerfile
```

-	Layers:
	-	`sha256:c8da4dbbb3f1210f7d42d092e26ed00fbf5862f24646e651ee9244dc0799aba5`  
		Last Modified: Wed, 16 Dec 2026 06:16:36 GMT  
		Size: 785.7 KB (785698 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff7783610ec0c61cbcaf72ae8b1973c1b442a23bf7ca9ad268d868b56e47e8df`  
		Last Modified: Wed, 16 Dec 2026 06:16:36 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
