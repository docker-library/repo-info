## `maven:3-amazoncorretto-8-debian-trixie`

```console
$ docker pull maven@sha256:f44e8c2afe0517380dba64c93da409c20995a23f6229704e02c491378aae5190
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:5df1f6cae14006b16fb2dbd0a15d2ed7060d55be96757565ecebaa69a9a37bbf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.8 MB (151802429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4569eb4bee8686d175ad8d38dc38a5ea94e98d5f02a0b504da01e5336261f1f8`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:17:01 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-1.8.0-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:17:01 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:17:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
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
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15d47249eeeb91a8726160e11c0d1d772081cb6fbb034378e0f3cb8681bd31a3`  
		Last Modified: Wed, 16 Dec 2026 06:17:42 GMT  
		Size: 112.6 MB (112607968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64481cc12ce47f5aa1e9e5c57499a474895a3b263d75de3a126af824d9e1b807`  
		Last Modified: Wed, 16 Dec 2026 06:17:39 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc36f24f229134a0aa22deb5d8f77d22e8e6ad3a47f202f886373c7883b6a00f`  
		Last Modified: Wed, 16 Dec 2026 06:17:38 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbd58d94feb8eb2eb90a802d48721dd6e61f1536e8526a99c9014035964825da`  
		Last Modified: Wed, 16 Dec 2026 06:17:38 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:47e32fbd039981a74b812cd21e506667e40af5ebd722a9ddaf42f8840a78c635
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3046387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c5e44c1d2b3b0ed98c7f28fc0512d26531a0f730b396cce7f25ebdb332c2f8c`

```dockerfile
```

-	Layers:
	-	`sha256:0f09617346a9b0eaa9219e1157d2fd9639c31a46573d279c8342ec4503093ee4`  
		Last Modified: Wed, 16 Dec 2026 06:17:39 GMT  
		Size: 3.0 MB (3028850 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1ea3dcccd7209f97ca3a662f684898d6d67a24dadd8f14af5ef832b8be0e08b`  
		Last Modified: Wed, 16 Dec 2026 06:17:38 GMT  
		Size: 17.5 KB (17537 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:12bbb1d71722af681c3c4f24a704638a9030220c12b9d8c9e66bd6433753b368
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **152.3 MB (152321741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa0888e7412062c75be97501dbfc69c0164cd180346fced8e18e33bc3c585604`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:17:25 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-1.8.0-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:17:25 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:17:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
# Wed, 16 Dec 2026 06:17:25 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:17:25 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:25 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:25 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:17:25 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:17:25 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:17:25 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:17:25 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:17:25 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:17:25 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:17:25 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:17:25 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e09eafed15adbc5a542e7bb6c98044b1750a36920604030100575d5ab7311dd8`  
		Last Modified: Wed, 16 Dec 2026 06:18:08 GMT  
		Size: 112.8 MB (112771429 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8571c2468d54a292923f6d73e37edc563b2838ea38df61a3ffecda87a4b344b9`  
		Last Modified: Wed, 16 Dec 2026 06:18:05 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8c6b6ff93772a2c62e3d84122be27b1c3c6111a6a5a4a25910df202d7074044`  
		Last Modified: Wed, 16 Dec 2026 06:18:05 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f85c9f8998f9f20ef12c8adfba3f1aacebc0cc24109794f7b8e21d98647ea5a`  
		Last Modified: Wed, 16 Dec 2026 06:18:05 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:c0c29d7b7c6792624601ac473825a5031217991d92460b9c7c755cd22c05aba7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3046956 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6387ca49236b39ddf207790bf71e4d4de0483edc7d21fdb6519ba5e3b626d468`

```dockerfile
```

-	Layers:
	-	`sha256:156a1dc023da31cdf93cd12e05371f88c0df58037cc51a79eb969d716d9f9d0c`  
		Last Modified: Wed, 16 Dec 2026 06:18:05 GMT  
		Size: 3.0 MB (3029250 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:081a380f0a5b2be7ec76e5308fbc80317e99f8e32eb629ec0f3fadc45a27137d`  
		Last Modified: Wed, 16 Dec 2026 06:18:05 GMT  
		Size: 17.7 KB (17706 bytes)  
		MIME: application/vnd.in-toto+json
