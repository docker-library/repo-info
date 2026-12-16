## `maven:3-amazoncorretto-11-debian-trixie`

```console
$ docker pull maven@sha256:eba947ad9f6eae13e4b2659c0829ce177f6a4d659f02659f1eed0372ac1ca354
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:3986aa53bd84d98287bffc7349ee8c161350bf1dd3b1a1aca741449c55c16177
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.0 MB (245012441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:145325a56962461eb84107459491a0928039cf46a9ea84e6fcb7d6bd70602954`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:14:31 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-11-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:14:31 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:14:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Wed, 16 Dec 2026 06:14:31 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:31 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:31 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:31 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:31 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:31 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:31 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:32 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:32 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:32 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:32 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:32 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8348b3b58892950299eceebe4e90005d1a25b26ed8b6d0512b4087f0a4d88bb8`  
		Last Modified: Wed, 16 Dec 2026 06:15:23 GMT  
		Size: 205.8 MB (205817972 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ec45b5bd28f7988aa686b13255ee92ee4895acd0a5c17cc1ac002e59f415570`  
		Last Modified: Wed, 16 Dec 2026 06:15:16 GMT  
		Size: 9.4 MB (9351284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d28dabc8a362d42b30c5c42c237858669fc0678eb3721a977e441658900a6af6`  
		Last Modified: Wed, 16 Dec 2026 06:15:15 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21631de4660593634fd05db466fedb0928ae28f1059be3f4cbdeb57e79f0c93c`  
		Last Modified: Wed, 16 Dec 2026 06:15:15 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:98c5782598c454e564cc3454ded976a8c7dab1d0f117ac673e17b9927db5c725
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3181095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6618e6c703bb13f32cb0fd75465226365b1b0d6be8a58e93cf71aea51aff521d`

```dockerfile
```

-	Layers:
	-	`sha256:9daab817fae8694c7e72f63ee5143c570550d789c7d127f0b768ddf02f030e9a`  
		Last Modified: Wed, 16 Dec 2026 06:15:16 GMT  
		Size: 3.2 MB (3163567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6754f6ec8b159aa341f01650cd866e97cc5ee6045a1dcb08bd3dd837960de62c`  
		Last Modified: Wed, 16 Dec 2026 06:15:15 GMT  
		Size: 17.5 KB (17528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:cdeab217270d4c8908cafc5a513a39e813f3cc9f1aea7eaea808ef148e035fd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **242.8 MB (242800168 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ae53895bd2d36be07d68c3a191d2479092e061f67dceb8ef17ca9fb09931d2c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:14:33 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-11-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:14:33 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:14:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Wed, 16 Dec 2026 06:14:33 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:33 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:33 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:33 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:33 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:33 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:33 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:33 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:33 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:33 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:33 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:33 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0ca445d22463fa80afd3a6917f828ebd283c8201ed48e7e214dfa467513f508`  
		Last Modified: Wed, 16 Dec 2026 06:15:22 GMT  
		Size: 203.2 MB (203249861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72767eceafdf4a9138903bacccbfe8778e9873bb1e5a35fd24193119e2237227`  
		Last Modified: Wed, 16 Dec 2026 06:15:18 GMT  
		Size: 9.4 MB (9351272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44308e7616aed24050dd4e69c55fcc65649c445879553c770f040b3d7e4f347`  
		Last Modified: Wed, 16 Dec 2026 06:15:17 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b31c92807743a14f8f8c007b850c470c19ed408c704e726a3d1761de64643bd1`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:1a716fa8a8e633b19c4f8db9d114b26a6938c5d1a4fc1eac5beb69f4b56e3e52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3181585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5651e874ebc5cd113d127d864a939c26084cfe49c8d1416a5ba9b6de56ca0cd`

```dockerfile
```

-	Layers:
	-	`sha256:ee18e18245145af7db41ae75baa7a339143980a8f2266a84e7d7f11d433f6a1b`  
		Last Modified: Wed, 16 Dec 2026 06:15:18 GMT  
		Size: 3.2 MB (3163887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6805ac46fe77b46659a233efc88cbbcb33fc583ece70d2616248fb0b1f374c44`  
		Last Modified: Wed, 16 Dec 2026 06:15:17 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
