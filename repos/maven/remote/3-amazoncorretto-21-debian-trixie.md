## `maven:3-amazoncorretto-21-debian-trixie`

```console
$ docker pull maven@sha256:b7a44bad620f454278f96223381f6907a880f720214e43e462dae29a0237c13e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:430828297097507c32fe2b8d33ad91d80ddbf38da8fda12eb106d3d05b6dccf0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.3 MB (259321970 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6ccf9bcd31b9c71ebb5df21f51b84b32065a13e6e15100ab7ca97c45f10906e`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:15:02 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-21-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:15:02 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:15:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 16 Dec 2026 06:15:02 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:15:02 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:02 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:02 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:15:02 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:15:02 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:15:02 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:15:02 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:15:02 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:15:02 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:15:02 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:15:02 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:227a38ada3dd1fad806a386cb385d00850c19a1de4d928606e38d3da52d75327`  
		Last Modified: Wed, 16 Dec 2026 06:16:05 GMT  
		Size: 220.1 MB (220127509 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cbd98209bbad96b42859008961a85a978fd48de8f9ab023b4275c4a2b03d350`  
		Last Modified: Wed, 16 Dec 2026 06:16:01 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b03ba2eeeb9a153bc73d533c98b933e565ea624abd83085fad5831e331975db9`  
		Last Modified: Wed, 16 Dec 2026 06:16:00 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28bbb066f965b0a87b282985b6153087133390f4e584681e29002d56bb4651d1`  
		Last Modified: Wed, 16 Dec 2026 06:16:00 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:397ef05bbaf43a13b70e6883f35bca34d0f1415d6700e0eba854f3dbdc0fc1b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fc12dc434cf13bfe0670cf5f189fb7d4d916a3c29a7e7f9086cfc24d60a968c`

```dockerfile
```

-	Layers:
	-	`sha256:3687d554e2bc53da652ef8cb7c8f9026ba2df3bf62d3f879f61463ca3388c8bc`  
		Last Modified: Wed, 16 Dec 2026 06:16:00 GMT  
		Size: 3.2 MB (3158321 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:310a0bceb4cc4ab234149f0fa7bec171db3e6e97db458a465343b55d5014f7ef`  
		Last Modified: Wed, 16 Dec 2026 06:16:00 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:bb67ea82ae297f76d23f09c0daef4f2ff45238fb52f8534b6b293f19c31c9df7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.2 MB (258187982 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35fb1d1c7272b8faddc6d4a8b5a8382da0d94308778f5c4af7f5fc0db593b92e`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:15:24 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-21-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:15:24 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:15:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 16 Dec 2026 06:15:24 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:15:24 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:24 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:24 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:15:24 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:15:24 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:15:24 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:15:24 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:15:24 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:15:24 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:15:24 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:15:24 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1eac044d82c4bf9bfa8ddb531e9c4e54166a2c97c007cbd143a94201250bbb8`  
		Last Modified: Wed, 16 Dec 2026 06:16:17 GMT  
		Size: 218.6 MB (218637672 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bee1ce7d45f533fe8f77333b917d415ef91dfa3053a9584de8707a679a2a14a`  
		Last Modified: Wed, 16 Dec 2026 06:16:13 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecb3b20c3a5eec48f8c0593a4fc044102b14c21d3dfabd8a192a7378bccb0395`  
		Last Modified: Wed, 16 Dec 2026 06:16:12 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a313b574b9703be79840613dcc17c3c7550a2f6137f3fd7b3e04e0ffca7722f9`  
		Last Modified: Wed, 16 Dec 2026 06:16:12 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:689b18b1c22f134bdcff5a8265091329f2f8e7568aeb4ed5256aa097c4790b9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:445dd978c29e054d90b03f6b0cda58739513e7c33862b22c35cede0a72a87990`

```dockerfile
```

-	Layers:
	-	`sha256:2221485c0e2a5720aae48f544185d3514bd903cc5e9941bde6b9206f8dce32d2`  
		Last Modified: Wed, 16 Dec 2026 06:16:13 GMT  
		Size: 3.2 MB (3158004 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:facbd607b6e2db22e881406e9c8441719bbdb2baf8d49696c8a2705f4bf40ee4`  
		Last Modified: Wed, 16 Dec 2026 06:16:12 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
