## `maven:3-amazoncorretto-11-alpine`

```console
$ docker pull maven@sha256:2f4bd55ab3667e810d8b011f935b59f9953a2d29e630af76afef69bfd77e624a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-alpine` - linux; amd64

```console
$ docker pull maven@sha256:bd64dc6a1c215b3f026be8a6c59a062db7e60e3b31ccf971c34f2564e2f387e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.5 MB (159524809 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c847eea9c29006b1d75c5529884febc88e4e57a3bcf15b2847c0dc97f4579bf6`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 18 Nov 2026 02:46:44 GMT
ARG version=11.0.33.1.1
# Wed, 18 Nov 2026 02:46:44 GMT
# ARGS: version=11.0.33.1.1
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-11=$version-r0 &&     rm -rf /usr/lib/jvm/java-11-amazon-corretto/lib/src.zip # buildkit
# Wed, 18 Nov 2026 02:46:44 GMT
ENV LANG=C.UTF-8
# Wed, 18 Nov 2026 02:46:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Wed, 18 Nov 2026 02:46:44 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Thu, 17 Dec 2026 02:11:20 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Thu, 17 Dec 2026 02:11:21 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:21 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:21 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:21 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:21 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:21 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:21 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:21 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:21 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:21 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:21 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:21 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6cdac157e08babd0b2ee2368f2c7af4b134cdab291b87107420553e2f2f365`  
		Last Modified: Wed, 18 Nov 2026 02:47:00 GMT  
		Size: 144.1 MB (144051743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e3d0defad5d563c6a7c19418eaa7660b42813bb4e32f18f92e05a32ec5364d5`  
		Last Modified: Thu, 17 Dec 2026 02:11:55 GMT  
		Size: 2.2 MB (2216884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2c8f41de47e7e0921d627f84b969d3bddf38ee88771cef9087750d34defed85`  
		Last Modified: Thu, 17 Dec 2026 02:11:55 GMT  
		Size: 9.4 MB (9401472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74a43a4750946a07ebf593bf87ab26dfe46c642b8e0cb86e1354bf038aa1106e`  
		Last Modified: Thu, 17 Dec 2026 02:11:55 GMT  
		Size: 880.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62480eb92122316f87fe550a05477a0ed4a1cc7488f3651d3c699f2fccb6ca4c`  
		Last Modified: Thu, 17 Dec 2026 02:11:55 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:5e5bbcb145be7077344b513b9860ce7aad47862762eb1f7d5b15bcdf478ab882
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **797.6 KB (797589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbbd7298094e3fa781d2416e91516408e32588e59f9dc835c68040f38f9491af`

```dockerfile
```

-	Layers:
	-	`sha256:2291c21c2816bb6d49d5b09fe5058e9069f768be902fb57a4c2040d4063b42bc`  
		Last Modified: Thu, 17 Dec 2026 02:11:55 GMT  
		Size: 783.1 KB (783061 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ea6631794dcb808e00fe575a981b8f28186ab06fad1b0faf98c4b01e2f91fbe`  
		Last Modified: Thu, 17 Dec 2026 02:11:55 GMT  
		Size: 14.5 KB (14528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:2ab18beb695d7bd703633013dee4e4a8c05be6a9e8f08c9f927de9e86dc2eb35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.3 MB (158260204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ad81d467c513471074f41d9bafbd412896a6b541bb25dafa984f79e695b8b4c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 18 Nov 2026 02:46:51 GMT
ARG version=11.0.33.1.1
# Wed, 18 Nov 2026 02:46:51 GMT
# ARGS: version=11.0.33.1.1
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-11=$version-r0 &&     rm -rf /usr/lib/jvm/java-11-amazon-corretto/lib/src.zip # buildkit
# Wed, 18 Nov 2026 02:46:51 GMT
ENV LANG=C.UTF-8
# Wed, 18 Nov 2026 02:46:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Wed, 18 Nov 2026 02:46:51 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Thu, 17 Dec 2026 02:11:06 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Thu, 17 Dec 2026 02:11:06 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:06 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:06 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:06 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:06 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:06 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:06 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:06 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:06 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:06 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:06 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:06 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33dffa0d8d7161e3966ea004f19975c11fb20e46cd9b3b3b25283e539a0c969d`  
		Last Modified: Wed, 18 Nov 2026 02:47:08 GMT  
		Size: 142.4 MB (142410797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c08cd4697c0af246efb8da1a72fe9011b34a52fb3a9402b18e7e62c78b678c92`  
		Last Modified: Thu, 17 Dec 2026 02:11:46 GMT  
		Size: 2.3 MB (2256294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81f2e333fb3df1c36c5063f129808d7c2995aaa1a3786969e51bdf21fab11cde`  
		Last Modified: Thu, 17 Dec 2026 02:11:47 GMT  
		Size: 9.4 MB (9401484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94f01cd9c234bcfe72a87d020c30090cd92d5141da52ebddcd3384f6cea60949`  
		Last Modified: Thu, 17 Dec 2026 02:11:46 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:623e97c78479b621c3ef1a201779d726b9a6afabb54e4a3fabe31977e008c97c`  
		Last Modified: Thu, 17 Dec 2026 02:11:46 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:d1ff16f2c47ad4c84e7f9bc5864bf510ce99b95ce2705b00248b85c262fe215d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **797.2 KB (797158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e770f5a5e41a4e652ac193dc8a1131785c3b94d1e5beceb37d9ef350cf41b3f8`

```dockerfile
```

-	Layers:
	-	`sha256:e197a02dfbbceeb8e37b1b3935e2f0145316d9bf1f227724f132c6b95f00c775`  
		Last Modified: Thu, 17 Dec 2026 02:11:46 GMT  
		Size: 782.5 KB (782497 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:827b05d6b56a86904b4c142666c1cf85df5d2a647d7f75f53d55b93906461ce1`  
		Last Modified: Thu, 17 Dec 2026 02:11:46 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
