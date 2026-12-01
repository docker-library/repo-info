## `maven:3-amazoncorretto-25-debian-trixie`

```console
$ docker pull maven@sha256:bfa6bda723c9ea00f6cce06897de3699d003c07e29106fb1a4abbb0f97a4ce4c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:9c5004fe9f1b8af848959dc1b9828bc6cad2fbfb25c90615b15b058c46837a05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.8 MB (274846522 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:009ada4d505883bf94869df95bc3bbd2359730e5c310d4f2d17465f5f32b01be`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:38:12 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-25-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:38:12 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:38:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Mon, 30 Nov 2026 22:38:12 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:38:12 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:12 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:12 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:38:12 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:38:12 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:38:12 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:38:12 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:38:12 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:38:12 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:38:12 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:38:12 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa61cb54e435cc993c7a6c98b9776ebcda8d3ca47b698380a4120af41ad3ebf`  
		Last Modified: Mon, 30 Nov 2026 22:38:39 GMT  
		Size: 235.7 MB (235652064 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4234f589086b41efebf0386cad6063bc1a19e781823b27f947511a819a2180eb`  
		Last Modified: Mon, 30 Nov 2026 22:38:34 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90d35474cbcd3d66bcf4e45cf656c763e26a471f6d45c7db9d692998ea008ecd`  
		Last Modified: Mon, 30 Nov 2026 22:38:34 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1ef6c36a48e53e0e677d255237797e7a5b5e6de1ee711d09d9aef4d7432dce3`  
		Last Modified: Mon, 30 Nov 2026 22:38:34 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:ce4a8c1013faf308c811b7e692f9bdc355b33691fbf93d5a9c750c0e4ba9d51c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3134862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7466c2b4dff1128152a13cc7c6cd5c394063f4cf99f86319cb41ce9be6b20778`

```dockerfile
```

-	Layers:
	-	`sha256:46b1c6e30f86eae533116d8e80de4479cb8c310ae067539bfd6342f60710dca7`  
		Last Modified: Mon, 30 Nov 2026 22:38:34 GMT  
		Size: 3.1 MB (3117334 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44118fcc567078a5774a13577251ba0bff7677a10032d19ddfc45286e0a77429`  
		Last Modified: Mon, 30 Nov 2026 22:38:34 GMT  
		Size: 17.5 KB (17528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:b9127ab8e1e1d17c7f71a6092ccc986b70f5de9bd5221f3d0e1c8b0c3eec8ea4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.9 MB (272909436 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e2a7cf59d7e0b90f43eee136fa7f2235659395e24d61fbc5e9dda986d8f0250`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:40:04 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-25-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 21:40:04 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 21:40:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Mon, 30 Nov 2026 21:40:04 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:40:04 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:04 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:04 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:40:04 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:40:04 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:40:04 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:40:04 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:40:04 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:40:04 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:40:04 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:40:04 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eff6a6bbaf9d13c0002a2504249d5b6283fe871337540a7bb298c004d08c2fb`  
		Last Modified: Mon, 30 Nov 2026 21:40:31 GMT  
		Size: 233.4 MB (233359113 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91927ec83e1f04c2fe97a3e9c2b3fbae34e617c0e4032c43e51cc3f11642565c`  
		Last Modified: Mon, 30 Nov 2026 21:40:27 GMT  
		Size: 9.4 MB (9351291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7529b03e1819820de0df21f5d36e6cf642db1ed50ee483957fdc982200b9b53`  
		Last Modified: Mon, 30 Nov 2026 21:40:26 GMT  
		Size: 845.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7e0b25fd3180cf84f7416530fd42158adf8df264426c95bba15ec45bf490220`  
		Last Modified: Mon, 30 Nov 2026 21:40:27 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:67c6c303bc602436701e87d2b7430af8d29c1131ceb68ff7f0b97c4db9c7c6fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3134684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a148aeba7ac7b707bd9b9878ce6fdad6be94f0409e5ba7abde2bff8e98d054f`

```dockerfile
```

-	Layers:
	-	`sha256:99e85cd4dcac977df41f2c630fe44c3e60aec72958120a88d27e28c2896e2083`  
		Last Modified: Mon, 30 Nov 2026 21:40:27 GMT  
		Size: 3.1 MB (3116986 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:175d00f2ddd8d4fb339c256bbfbde39bc8bf99e02a1a0d2116168e6e29f90d1c`  
		Last Modified: Mon, 30 Nov 2026 21:40:26 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
