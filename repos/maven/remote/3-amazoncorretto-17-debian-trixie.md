## `maven:3-amazoncorretto-17-debian-trixie`

```console
$ docker pull maven@sha256:5e12b1727061f65aa0021fc031658796173a71de77957bcd68eeeae427b33509
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:0f4ba20729fb790e9ec95797446263b2367be6082ce7c041c980cbf0f827f317
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.2 MB (241167999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b1d62976d3647bcb0a89fdedda86c68d538692f30de41f674d10a69ca9e7dbb`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:37:31 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-17-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:37:31 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:37:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 02 Dec 2026 08:37:31 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:37:31 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:31 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:31 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:37:31 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:37:31 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:37:31 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:37:31 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:37:31 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:37:31 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:37:31 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:37:31 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2558d286f4a188315483d806fbcbb39412a0f11f1046c96afc598d315d31bbe1`  
		Last Modified: Wed, 02 Dec 2026 08:37:54 GMT  
		Size: 202.0 MB (201973533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90851680299b0b427495c75ab0204a6d143b68d0c131d5ab04d9cde0a9a882ae`  
		Last Modified: Wed, 02 Dec 2026 08:37:50 GMT  
		Size: 9.4 MB (9351283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e744560a6b8c3a66bbcb52d6b183b9d97fc27ba3136bfbe04e9ddfbc2d44621`  
		Last Modified: Wed, 02 Dec 2026 08:37:50 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e21aaf45d8c3e0b61e993b6c9ee265b5f3a89c646a21c7a99a9631ac37ec5156`  
		Last Modified: Wed, 02 Dec 2026 08:37:50 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:3a1f4338c4d86166c97401a1bf83c33ad9f2af13548dffb956ac837ad106a9e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3125862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db496e4440abee7891d568ab568a8a10eb556b295fe3aed14ce10b8cd355810`

```dockerfile
```

-	Layers:
	-	`sha256:ce629661aaa89905d68fd15293353bb6b4b065b68ae8a6cf57e9711658c42646`  
		Last Modified: Wed, 02 Dec 2026 08:37:50 GMT  
		Size: 3.1 MB (3108333 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45b717c438118207c224f7946b10762807fd07f5bbe06c472e570fe6e3bf3432`  
		Last Modified: Wed, 02 Dec 2026 08:37:50 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:07b10fe4a27993c8052f2dbd9104ce54edf72d4b67c775a1f9389807496795ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.2 MB (240196538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c51437913e3c5d097e688b82c9003cda240a9041ee78e2a527da96b777b32188`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:42:50 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-17-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:42:50 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:42:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 02 Dec 2026 08:42:50 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:42:50 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:50 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:50 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:42:50 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:42:50 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:42:50 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:42:50 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:42:50 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:42:50 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:42:50 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:42:50 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1baed60ce5dcd3af3d16a67831b199004a19a44d43ccb9edd87ddc9faaa21bfc`  
		Last Modified: Wed, 02 Dec 2026 08:43:13 GMT  
		Size: 200.6 MB (200646221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72b63c9892ee868f32b716c31cbca034cf1b88b06b58eb20e124675a66387598`  
		Last Modified: Wed, 02 Dec 2026 08:43:09 GMT  
		Size: 9.4 MB (9351282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcbfa75a767587bafc152c9b2910f18c7974cf1a7cc99f8e74c441ac03feb19d`  
		Last Modified: Wed, 02 Dec 2026 08:43:09 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0985662373144931588c9c54005c98c9d2c53f6da79c5e3b7cf347afb87952d`  
		Last Modified: Wed, 02 Dec 2026 08:43:09 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:68eeb9002b2e69799de0313b11a627ae714ed974bf9f4d3e4c9ff6aa9e1fdf5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3125686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4425906a57960ea9777c042100091cbfea0a3b4b955181b57af9d629bfc3ae0`

```dockerfile
```

-	Layers:
	-	`sha256:6fc8abc463f9a6a2c9ffeadd616424e7818e7b179fc626c8dc178b82638f514f`  
		Last Modified: Wed, 02 Dec 2026 08:43:09 GMT  
		Size: 3.1 MB (3107988 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:49ff162776767039f02bc684aeb3bd3417da815559993505e566ff264562a015`  
		Last Modified: Wed, 02 Dec 2026 08:43:09 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
