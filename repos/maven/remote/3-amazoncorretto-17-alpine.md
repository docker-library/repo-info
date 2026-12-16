## `maven:3-amazoncorretto-17-alpine`

```console
$ docker pull maven@sha256:3fa8eedb8d60270b1cb182b2651a7ddb1140d7ab6bc07f3a7e6c8ca358561666
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-alpine` - linux; amd64

```console
$ docker pull maven@sha256:02bcab2fd1236afdf854a58bd14631e2d925c6d4a6b307f1fff7cc0d1624aca4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.7 MB (164652223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30e2ed4423ecf59d5cdb0295791c776931e943fab8e08641c8d1a8a738d27bcc`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:33:44 GMT
ARG version=17.0.21.1.2
# Tue, 17 Nov 2026 21:33:44 GMT
# ARGS: version=17.0.21.1.2
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-17=$version-r0 &&     rm -rf /usr/lib/jvm/java-17-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:33:44 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:33:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:33:44 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 16 Dec 2026 06:14:15 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 16 Dec 2026 06:14:15 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:15 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:15 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:15 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:15 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:15 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:15 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:15 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:15 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:15 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:15 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:15 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b95797276e73e66fcdff0ab1985c8374722b08b89a5100061ceacca9ac117467`  
		Last Modified: Tue, 17 Nov 2026 21:34:00 GMT  
		Size: 149.2 MB (149229779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa88f2d9e308d416f651324e9597c08a92d7b7bffb0065c18153262d5c58e9da`  
		Last Modified: Wed, 16 Dec 2026 06:14:45 GMT  
		Size: 2.2 MB (2216486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e59425571806cd754e4b132ba06da333c8130dc8b8df76804f125f4029cfc1d`  
		Last Modified: Wed, 16 Dec 2026 06:14:45 GMT  
		Size: 9.4 MB (9351279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68ddd4072503576be08e49adb133fa102c87f7e3f20f2b2f4c0178a63c1101ee`  
		Last Modified: Wed, 16 Dec 2026 06:14:45 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d5619207663d6d3179ed9a0f32be4d8df71aa38891f3b16da72db3d94280513`  
		Last Modified: Wed, 16 Dec 2026 06:14:45 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:e2e7ac2f195c98c12c3c43e5054fa1c6ca08c26e313507c84b45a92b32828131
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **792.4 KB (792429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f109dd87cd2e2341268cd34fa6d527ceb333ed8f46acc6b03e381bd240caae0b`

```dockerfile
```

-	Layers:
	-	`sha256:aa42801e470068a950ae4370eb9f84c5997beb48203137fba7f69cd43cd8f6df`  
		Last Modified: Wed, 16 Dec 2026 06:14:45 GMT  
		Size: 777.9 KB (777901 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a47b6353f5fc849e47ef335b2d356583fb89b12cb6b3f393d647a67c7bd1586`  
		Last Modified: Wed, 16 Dec 2026 06:14:45 GMT  
		Size: 14.5 KB (14528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:7a48f2485a90823bb3466327326250808acacb5e82d806232217a114b2de6547
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **163.5 MB (163514773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb12818993a2e567474aeb4afbf560ca85b575ce49ec18fd325fc6811f65dd1c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:33:45 GMT
ARG version=17.0.21.1.2
# Tue, 17 Nov 2026 21:33:45 GMT
# ARGS: version=17.0.21.1.2
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-17=$version-r0 &&     rm -rf /usr/lib/jvm/java-17-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:33:45 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:33:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:33:45 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 16 Dec 2026 06:14:40 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 16 Dec 2026 06:14:40 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:40 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:40 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:40 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:40 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:40 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:40 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:40 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:40 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:40 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:40 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:40 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7442f375da949080f7de01e62281119d6d722d528c0874e3815bdbf11cc206f`  
		Last Modified: Tue, 17 Nov 2026 21:34:03 GMT  
		Size: 147.7 MB (147715739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:198af49e9b4f296d0adf9f2dbd299dd047ce9e9a2989540c655d72a4c759383d`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 2.3 MB (2256152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9fad9b1739d9dedba5212f56d06d0a0a4342e9f4f527e393d5ef5b3f86490c0`  
		Last Modified: Wed, 16 Dec 2026 06:15:14 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:baa488dc4581a906dee5fddba60553e8d7bc203561d2c2b61410b024504c3aa6`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 853.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c64e820c7bd2e6a07aa0c6d5b2c4c87f04320bd02f5d8bf83befbcdabc0221f8`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:0f9cc8237e6e825efc14bd195bbf2c5d99685b609eb498b879728ad20e69d726
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **791.4 KB (791361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:841af4b355aadffecdc373fb69c5203af9f40e6190571c0515dacacb2e886e0b`

```dockerfile
```

-	Layers:
	-	`sha256:5ed36864127a548f2a49726c8faaa65ce1b271870fd0b8e545cf0e65d1524397`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 776.7 KB (776700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f0996751b4c3171f1ab3bd38b925ac6322b12bf8f6ed49976af6a0969356828`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
