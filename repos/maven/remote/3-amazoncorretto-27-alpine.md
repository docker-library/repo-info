## `maven:3-amazoncorretto-27-alpine`

```console
$ docker pull maven@sha256:8a29245bcd3e7380cbac9e89f0a61c5f94c63eae43431c52096a8877716b9660
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-alpine` - linux; amd64

```console
$ docker pull maven@sha256:631a85babd0646f274d22c7586ee74933a2236ac661b231a756a1ba09dac1d6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **198.9 MB (198925405 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f61916a9aa4bbbcba49a776c5d399218f402e83e92782db33f6a66b3cc540c8`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:35:32 GMT
ARG version=27.0.1.1.4
# Tue, 17 Nov 2026 21:35:32 GMT
# ARGS: version=27.0.1.1.4
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-27=$version-r0 &&     rm -rf /usr/lib/jvm/java-27-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:35:32 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:35:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:35:32 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Thu, 17 Dec 2026 02:13:23 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Thu, 17 Dec 2026 02:13:23 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:13:23 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:23 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:23 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:13:23 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:13:23 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:13:23 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:13:23 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:13:23 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:13:23 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:13:23 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:13:23 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c196f8248b1bcf45ed9f94ac04ead94b6524fe7ed222a3b0b7e0a57cfa2345f6`  
		Last Modified: Tue, 17 Nov 2026 21:35:52 GMT  
		Size: 183.5 MB (183452194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f56376028c86a45b5222934ae7ed2ca31a0eda522ee1d13439e11c4f4c2a768d`  
		Last Modified: Thu, 17 Dec 2026 02:13:57 GMT  
		Size: 2.2 MB (2217031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c199df88724d86cf3f5bb61904e82568bacae1a9f57a1449b104c31efbc5040`  
		Last Modified: Thu, 17 Dec 2026 02:13:57 GMT  
		Size: 9.4 MB (9401472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e8a5da6ed9cc20e804dfc5cf62d0eb76faff278a4b4960b11aa411811bc2404`  
		Last Modified: Thu, 17 Dec 2026 02:13:57 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ec48a858238b4000b981ebe137d6255e2a3b981bb308534356249860f00b93c`  
		Last Modified: Thu, 17 Dec 2026 02:13:57 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:0c35b839a82059ddcb30c199fa517d3e1ec654f1cfe1e740dc1c0caaed352438
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **787.0 KB (787005 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:949628f72ce3338078940340f9fcbf6dea6c719ca7019dac923bc0da03f6e1c2`

```dockerfile
```

-	Layers:
	-	`sha256:8bd8cee3a8634e7f58d47ca6bdfe53433373830ccc8c9c9701b2d8d01709796e`  
		Last Modified: Thu, 17 Dec 2026 02:13:57 GMT  
		Size: 772.5 KB (772478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:025d8eab1f42b77fe2ebe697360c10e360993da1007dd90c306a010a38a78b08`  
		Last Modified: Thu, 17 Dec 2026 02:13:57 GMT  
		Size: 14.5 KB (14527 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:9fce72cce629e764e8a2ddb08eb1417cad038c27ff38c1c6003ee64db2f682c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.9 MB (196939733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a243ba25beea865e7dabe031bb74d0493b9c7efd2ceecf204742b9ea605d6f73`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:35:35 GMT
ARG version=27.0.1.1.4
# Tue, 17 Nov 2026 21:35:35 GMT
# ARGS: version=27.0.1.1.4
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-27=$version-r0 &&     rm -rf /usr/lib/jvm/java-27-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:35:35 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:35:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:35:35 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Thu, 17 Dec 2026 02:13:16 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Thu, 17 Dec 2026 02:13:16 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:13:16 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:16 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:16 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:13:16 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:13:16 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:13:16 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:13:16 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:13:16 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:13:16 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:13:16 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:13:16 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b01843f82117616cde1f2d288182cb74f549946c6c545c8e460bd73f901351cc`  
		Last Modified: Tue, 17 Nov 2026 21:35:57 GMT  
		Size: 181.1 MB (181090334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4073466f206a1e6259ed703f9e3e98fee22e7a77108a4d9dbcff38f017350b45`  
		Last Modified: Thu, 17 Dec 2026 02:13:55 GMT  
		Size: 2.3 MB (2256287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:feadf1b07f20825d1d51f5b6122b9b38ea0bb5d6d20594710758a55807930e56`  
		Last Modified: Thu, 17 Dec 2026 02:13:55 GMT  
		Size: 9.4 MB (9401484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4913ee03a72e98a01800c05ccb20d92461ee0c79eb2134da5c6fb935e5933b16`  
		Last Modified: Thu, 17 Dec 2026 02:13:55 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a888964e90c7472872f6b20d3b491d2a579804a0b01e080e5f3dd6ddecfed874`  
		Last Modified: Thu, 17 Dec 2026 02:13:55 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:397e7a58c80a6901b3b67f0f0590614edbf8284f9b46b2d2409a03959343eb58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **785.9 KB (785935 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11cc909cc037d01e82e653315f513eb372cb09c0ae19445d30dfa36ce5380d9d`

```dockerfile
```

-	Layers:
	-	`sha256:3bbb52059a7a9be49c5d856b909b2fcdf23858895dfb00c7e4922f353ead732b`  
		Last Modified: Thu, 17 Dec 2026 02:13:54 GMT  
		Size: 771.3 KB (771274 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:386309fb0794b2698b33eb6b45000b1e4781984e25a7cb67ad37f957dc129c1f`  
		Last Modified: Thu, 17 Dec 2026 02:13:54 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
