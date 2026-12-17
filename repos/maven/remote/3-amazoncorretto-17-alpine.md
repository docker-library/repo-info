## `maven:3-amazoncorretto-17-alpine`

```console
$ docker pull maven@sha256:25582dd4e8bc3f2383d24507106c030ec6b746215180db1e3de1ce6db14bcab2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-alpine` - linux; amd64

```console
$ docker pull maven@sha256:f9c38f27d2e4fa6830be825b924aa66a61467e3644c1f1a9f3b615528bafbccd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.7 MB (164702472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e822ce29677de4ceb64fc6113d3c2f3f086e27249eeb4e5419327724913e9298`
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
# Thu, 17 Dec 2026 02:11:33 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Thu, 17 Dec 2026 02:11:33 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:33 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:33 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:33 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:33 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:33 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:33 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:33 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:33 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:33 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:33 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:33 GMT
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
	-	`sha256:0c03b0ba8633c0a084822d8d5ddef00addff386fd788d97218d96a42f5ec5486`  
		Last Modified: Thu, 17 Dec 2026 02:12:11 GMT  
		Size: 2.2 MB (2216493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb6e0be1014967494139de2c52a09f2d4e9cf804a7cd90498cf0e6873cef3fc`  
		Last Modified: Thu, 17 Dec 2026 02:12:11 GMT  
		Size: 9.4 MB (9401490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2379b4cc2dda2b7ff57321bb5581e12337f68476be2722aa25d496ebe749f34d`  
		Last Modified: Thu, 17 Dec 2026 02:12:11 GMT  
		Size: 880.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7339aa1d6122e664a4185db0c3712dc77aaf52952fa749f89ef138d94a973b69`  
		Last Modified: Thu, 17 Dec 2026 02:12:11 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:7590fd310fc7e830a1a66708695aa19c1fe4d66a0dd26b83d4832e799adb7775
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **792.4 KB (792441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a16cabb95248e4f972b789cef7b11cb16d5622695a59bace73b2120e09a380f1`

```dockerfile
```

-	Layers:
	-	`sha256:53eb6af4663a45df3c69786078d0cc0efc2dbf4e724e3dba32b27029fa8159af`  
		Last Modified: Thu, 17 Dec 2026 02:12:11 GMT  
		Size: 777.9 KB (777913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39b1ca39a1ed41312b31b6737c3ea2fbdb3b51ae12fe77e9f03c2a8967d1cbd0`  
		Last Modified: Thu, 17 Dec 2026 02:12:11 GMT  
		Size: 14.5 KB (14528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:48d6ef5b8b34196b981b9b48676c848c2394fd2f25e0c696a8ff33290a06d921
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **163.6 MB (163565004 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95aaa3db8ff6fc98317ffd9328d41a4281e1ffc87170216f6f079d7153ffa62a`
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
# Thu, 17 Dec 2026 02:11:16 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Thu, 17 Dec 2026 02:11:16 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:16 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:16 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:16 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:16 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:16 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:16 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:16 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:16 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:16 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:16 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:16 GMT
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
	-	`sha256:4966821924707e02fcdaba34fd3e482bd3a7c62d7a3f1156ddee0a249009605c`  
		Last Modified: Thu, 17 Dec 2026 02:11:59 GMT  
		Size: 2.3 MB (2256152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0182ecd66cda6390801557c71142fc7a8b26171dafabc2a80221dcb3fc49891f`  
		Last Modified: Thu, 17 Dec 2026 02:11:59 GMT  
		Size: 9.4 MB (9401484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ffbfe933d9e5a8545f51a8c6e75b4e5ec4c86fd7e7a2b2ff2a6739e60804121`  
		Last Modified: Thu, 17 Dec 2026 02:11:59 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:138144b072876d49f4ebad4ca9c438c2d94aad6236eb78526f282b2d0d380eca`  
		Last Modified: Thu, 17 Dec 2026 02:11:59 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:ac7079f6b273e0701a4fe98b90775a58d6d7d1e0c8dad5f7ae867f0cab81bf88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **791.4 KB (791373 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f01256c1a1d51d9a6efa987081fac0f1f248d41add70d018a4f1eb7374e2af08`

```dockerfile
```

-	Layers:
	-	`sha256:0823e3c87ac9e921e1be7fa3c62ad823ffe9937a48eebbdba03b255fa1db1796`  
		Last Modified: Thu, 17 Dec 2026 02:11:59 GMT  
		Size: 776.7 KB (776712 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6414baefa883bb487eeaca3a25a1d4977a0f2ec76c8135e8ec2ee68fc6a51524`  
		Last Modified: Thu, 17 Dec 2026 02:11:59 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
