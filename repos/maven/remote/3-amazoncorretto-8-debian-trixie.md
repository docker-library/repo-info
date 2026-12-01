## `maven:3-amazoncorretto-8-debian-trixie`

```console
$ docker pull maven@sha256:1b7e0497fb00726dc71980ec9ea0715f4160c73237d0a0feb9d473e65c04cbe1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:219a1703c5a389f9aa6afbf6c9e884b1d81873e5dcc384ef0523d38aceb1667c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.8 MB (148825685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:239a2d62609671ecb42c81e8980bcc0684fc680752c0b735cef9eec183b141b5`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:38:59 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-1.8.0-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:38:59 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:38:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
# Mon, 30 Nov 2026 22:38:59 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:38:59 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:59 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:59 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:38:59 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:38:59 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:38:59 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:38:59 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:38:59 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:38:59 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:38:59 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:38:59 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f51bb1915992b2493ea2bf6fec39ca89abfcd2b3f6701c8521fe1c60dbafb45`  
		Last Modified: Mon, 30 Nov 2026 22:39:15 GMT  
		Size: 109.6 MB (109631229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81309b186ab18133dcb9de350fae0501c8404e8c865fbaf51d3464bdb7f14866`  
		Last Modified: Mon, 30 Nov 2026 22:39:12 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4a9f90624399cc2b5cae3cdb54d453a8a8d6f7d394b7da5c67c2104fb74f443`  
		Last Modified: Mon, 30 Nov 2026 22:39:12 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f61c1b40924878c8d1d129368fc2d4d957b85514241d63f4e60bd3794dad02`  
		Last Modified: Mon, 30 Nov 2026 22:39:12 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:06459b58c2b17f9a52000be6ad4f3486431be130f997247b10bb596df38b2512
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2985665 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24419cd3c0c552384667d62f2fb28b058e007982d5fa7c87995a2fe36e10e763`

```dockerfile
```

-	Layers:
	-	`sha256:f4296344de88ce1a0f86950211db996c28a7ffd3600bfcc257b93e85bb723e47`  
		Last Modified: Mon, 30 Nov 2026 22:39:12 GMT  
		Size: 3.0 MB (2968128 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e8255a39a27fb162cff2ab975c9d77652ffc4df66f872445488086d643343743`  
		Last Modified: Mon, 30 Nov 2026 22:39:12 GMT  
		Size: 17.5 KB (17537 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:6ea51f7bbfa217d0b0422a7c1ad15fa3d60f2f0d6615377158b3cde97810d5af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.0 MB (148977366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7567af8848234b3744543158d95d2ad579dd56fdad68c2351a3b54013b5c9fff`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:40:39 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-1.8.0-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 21:40:39 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 21:40:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
# Mon, 30 Nov 2026 21:40:39 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:40:39 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:39 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:39 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:40:39 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:40:39 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:40:39 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:40:39 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:40:39 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:40:39 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:40:39 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:40:39 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1637f432719be51bd573745dff3d249f6106e0330ecd08a6beb4cb0ae988548`  
		Last Modified: Mon, 30 Nov 2026 21:40:56 GMT  
		Size: 109.4 MB (109427033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81735d904a24020d18ad3a3234ee8c8f692cb5f08bca8a397bd53c01fc99f2c5`  
		Last Modified: Mon, 30 Nov 2026 21:40:54 GMT  
		Size: 9.4 MB (9351302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72a0ff41d84b081b9bcdb61a0a7ed15be6baadb6754f0be4bac402bdbd3e86e3`  
		Last Modified: Mon, 30 Nov 2026 21:40:53 GMT  
		Size: 845.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3e51e9234f8801292b72869209b167e3481ccd4ae11fc102ee900d8c2490431`  
		Last Modified: Mon, 30 Nov 2026 21:40:53 GMT  
		Size: 152.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:2cc5565f0d2fc085b2f5e98765f54a9b40173432e2c1bdcdef5aa243bd739839
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2986206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0e9001401ff5224a616eaf65c0238aeb136b6eaeecb6bec9685e997f938def4`

```dockerfile
```

-	Layers:
	-	`sha256:dccad5009d3ccc3e58b900cceab1985437183dfb24ec705239cafc2dd5c40117`  
		Last Modified: Mon, 30 Nov 2026 21:40:54 GMT  
		Size: 3.0 MB (2968500 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9beed8489c95134c2d22412b37ccc31ce539f1faed6cceeced5acb8e4af39a89`  
		Last Modified: Mon, 30 Nov 2026 21:40:53 GMT  
		Size: 17.7 KB (17706 bytes)  
		MIME: application/vnd.in-toto+json
