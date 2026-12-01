## `maven:3-amazoncorretto-27-debian-trixie`

```console
$ docker pull maven@sha256:27d10081d37149e56bf5778ebbf344a96fc576a020f745db116304f32e8a0e67
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:e96eb9eda24eeabe7e1ef666b1cebe7bc6b22493de264a3d16607d603b5972ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.1 MB (277072452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2fa93230a97cb272126edd5a44542c02cfe62602a564e9422355c9a82f3d14d0`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:38:40 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-27-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:38:40 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:38:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Mon, 30 Nov 2026 22:38:40 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:38:40 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:40 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:40 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:38:40 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:38:40 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:38:40 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:38:40 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:38:40 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:38:40 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:38:40 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:38:40 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61ef8b217c1dccdf65d9ef4404a19264e2716dc61032742a6f014b28f2dfc070`  
		Last Modified: Mon, 30 Nov 2026 22:39:05 GMT  
		Size: 237.9 MB (237877990 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e3c01332cacbf8902ea20610c28ea61dee86dd6c3bcfc9688505348e6ef057f`  
		Last Modified: Mon, 30 Nov 2026 22:39:00 GMT  
		Size: 9.4 MB (9351280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27aae768a523167aae13ba1926f9caac9cb3b1e02db24027a01ae6b9f52fb67b`  
		Last Modified: Mon, 30 Nov 2026 22:38:59 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67acca8fc7937c6614d0a33f990f277dab0ff1e24a526e1f6891cb617a76641f`  
		Last Modified: Mon, 30 Nov 2026 22:38:59 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:3561077f646e23893184b2e19c92620c3b5fc5bb276fa69e9febeaad4066b9ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3120427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69638d8f40fd178113a9a39ea0671d7dec3e0b7157f9530d6caec9f57f12214a`

```dockerfile
```

-	Layers:
	-	`sha256:420300cd0579ce991f831cac3426c7040982fea104291ec82c895b19516c766c`  
		Last Modified: Mon, 30 Nov 2026 22:39:00 GMT  
		Size: 3.1 MB (3102898 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:115a62a0ed00da66cec0e0779317dd1581be0e1c474c9f0c5c3956e7b4f1f2da`  
		Last Modified: Mon, 30 Nov 2026 22:38:59 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:68e24a579abe4a26c1436dbf07fad591ad8b9a8c9d4d90166ea0b54f376d3512
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.2 MB (275168388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:301e5609bd17382ba6da9ff48bcc5e319ad10914987368a606aa37c6039d9b09`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:40:14 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-27-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 21:40:14 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 21:40:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Mon, 30 Nov 2026 21:40:14 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:40:14 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:14 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:14 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:40:14 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:40:14 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:40:14 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:40:14 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:40:14 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:40:14 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:40:14 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:40:14 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e5544c5730ed53a4efb54b33e0bad7ea924351dbc87ddfe86c7b584c9ac00b6`  
		Last Modified: Mon, 30 Nov 2026 21:40:41 GMT  
		Size: 235.6 MB (235618062 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a058492f0662673bf94134c7ac3750879a6f999442cb6a4e6c52480b6efcbddc`  
		Last Modified: Mon, 30 Nov 2026 21:40:36 GMT  
		Size: 9.4 MB (9351291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39f28d298e261c0a2d4ed89d9166427e3af4b89fa8f4d0aa7fb8af0ea33b023`  
		Last Modified: Mon, 30 Nov 2026 21:40:36 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44179c07474d4587dfe3ab66a74a7af247872f91a3670ec189189a841933ab10`  
		Last Modified: Mon, 30 Nov 2026 21:40:36 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:847f2656c584be4f8750ca73c41fc8935bbc0caebe0cd61eda94815ce631ec97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3120248 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:755e4a0ed7c19aebe7b9a07e48b10a80b61bbce1776acd3123f29206e8e8b6ee`

```dockerfile
```

-	Layers:
	-	`sha256:7da6de0b11127a12d72e665c25d7dddd05e5e59be805060dad7525f1ce8d059c`  
		Last Modified: Mon, 30 Nov 2026 21:40:36 GMT  
		Size: 3.1 MB (3102550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f781c16ef836aca5daa40056e3eac7821be72f1a281f1966900ce2ee92b02075`  
		Last Modified: Mon, 30 Nov 2026 21:40:36 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
