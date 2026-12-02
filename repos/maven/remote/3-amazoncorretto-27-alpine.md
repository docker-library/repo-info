## `maven:3-amazoncorretto-27-alpine`

```console
$ docker pull maven@sha256:ac7799c50ab3fc7be6b278337f1eea25e971d3eb88f9a420c486caa4fe9d75dc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-alpine` - linux; amd64

```console
$ docker pull maven@sha256:20d29da754b043ad244e25e66089b381931158aa702d82f97140322e9624ec1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **198.9 MB (198875165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5580a1ca421a00c751e1424240abfe77581e264b75b23bea7f6012409765f39c`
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
# Wed, 02 Dec 2026 08:38:20 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 02 Dec 2026 08:38:20 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:38:20 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:20 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:20 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:38:20 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:38:20 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:38:20 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:38:20 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:38:20 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:38:20 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:38:20 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:38:20 GMT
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
	-	`sha256:20554f11f0ec6703a858195f521316bf5ace36b0c5061923c9083e54ba6bac54`  
		Last Modified: Wed, 02 Dec 2026 08:38:28 GMT  
		Size: 2.2 MB (2217017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd087eee1dee3b151599493b206aa1c33b033a71bc83221829562bfbbf319e93`  
		Last Modified: Wed, 02 Dec 2026 08:38:28 GMT  
		Size: 9.4 MB (9351275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c888974c6ecfe635776b0d4425bbd635a16eb47e5c1cdc0ee740a1e18d0b7193`  
		Last Modified: Wed, 02 Dec 2026 08:38:28 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c42155643735917f9ec3c55cc9feea2a1c4dbca027ad91317f71dcc3d604b807`  
		Last Modified: Wed, 02 Dec 2026 08:38:28 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:1eff177cb92d1a20b07ece338b08e14aa6c105128bbc21882de5a479a5900f10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **736.3 KB (736265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84111ccbdfd800f57e91f9cbb5d7f03d6870ae227ab4916364d8cea65724a0f8`

```dockerfile
```

-	Layers:
	-	`sha256:b0ab56e17cc7dd581f66364ac955f2230c796e7382753623c036904b5c4beb68`  
		Last Modified: Wed, 02 Dec 2026 08:38:28 GMT  
		Size: 721.7 KB (721737 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8bee5fed3f7b06e54149198206afa32ff4f68208c637c9e95a9b082138534a08`  
		Last Modified: Wed, 02 Dec 2026 08:38:28 GMT  
		Size: 14.5 KB (14528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:816e39210c7bb1d8daf3223eefd5bbf49734375cd66b79e369cb8b3bb4fe1c84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.9 MB (196889495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b64d52ded3c55e918a5a5b069b02ce3ccfc3f39484db19524707d75bf6670a9`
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
# Wed, 02 Dec 2026 08:43:52 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 02 Dec 2026 08:43:52 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:43:52 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:43:52 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:43:52 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:43:52 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:43:52 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:43:52 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:43:52 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:43:52 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:43:52 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:43:52 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:43:52 GMT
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
	-	`sha256:b7e851e6f2ad5f1a908b45171e9ac9a29455475d4ffcc5d0355e7fe94549f3d6`  
		Last Modified: Wed, 02 Dec 2026 08:44:00 GMT  
		Size: 2.3 MB (2256281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7224f38192d446c30f43510d484306f3ffed69f7c0af6cb25fd75ce6771186f8`  
		Last Modified: Wed, 02 Dec 2026 08:44:00 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:133bd5ef270cbc7314c3b857c94711473028138544760a289380d5914c9bc24a`  
		Last Modified: Wed, 02 Dec 2026 08:44:00 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:440ae8ee21ec89ce864c163a31fc20b975baa0c98a22f57aed5d05613a8f2835`  
		Last Modified: Wed, 02 Dec 2026 08:44:00 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:07020eae9c5b24469972b813f43ba9b938071ef62e7f55639bd3a1e99fcf734f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **735.2 KB (735152 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d6adaf6d5f2d0474e18ea124cd77852fffeaecadc944476f74c9759951508ae`

```dockerfile
```

-	Layers:
	-	`sha256:a9c2b2dd0b8de34ebcb3135223737088c12a27301b4a3d5fe202d19655680705`  
		Last Modified: Wed, 02 Dec 2026 08:44:00 GMT  
		Size: 720.5 KB (720491 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae8cf20f5735ce7e41e8eebae087522a0cb573d83bc43b7a006c5361661b198a`  
		Last Modified: Wed, 02 Dec 2026 08:44:00 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
