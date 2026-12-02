## `maven:3-amazoncorretto-21-debian-trixie`

```console
$ docker pull maven@sha256:7b0a24def554860d089dda6855d76f7de8795cb46d78d3e8e6b10eb5108f2894
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:4839368bb963e1cd42588f20fa11a58f2afb5fba27deb8f5ca479217f507d7cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **256.3 MB (256346390 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23ade7235ca7397c238343fe83c28cd83d290b0edd07ffdc9b6aaa6dd64f5712`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:37:50 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-21-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:37:50 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:37:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 02 Dec 2026 08:37:50 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:37:50 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:50 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:50 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:37:50 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:37:50 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:37:50 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:37:50 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:37:50 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:37:50 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:37:50 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:37:50 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1816b8ca5f520475316dbf9265774fa6ebf03bb32ad477ee7cea2d9634374716`  
		Last Modified: Wed, 02 Dec 2026 08:38:15 GMT  
		Size: 217.2 MB (217151933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b72b722b78c11560f14a59dbaf407b27c5a788e0308f0b200cc5741a0f06f46`  
		Last Modified: Wed, 02 Dec 2026 08:38:11 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7688f7b44c4ff00eb840ca508098c3fe6c84a6e5dda6c5361b85238ee083490c`  
		Last Modified: Wed, 02 Dec 2026 08:38:10 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14b355a3d364974e4ffe7a39f904db36e23d25ad8c8ffb39b0c18af1172f5b6f`  
		Last Modified: Wed, 02 Dec 2026 08:38:10 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:9044518e58a0ed076243ec6692d32e8c58d56eec037593968759c8710373ecb2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3125763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba06100438c4ff379d2e556c243948e50695febe58369bed15ce2562d26d8cc5`

```dockerfile
```

-	Layers:
	-	`sha256:e4e32f3c29094911ee3bb896d46254251cdce83a337f8b582db6cc75e2a61e21`  
		Last Modified: Wed, 02 Dec 2026 08:38:10 GMT  
		Size: 3.1 MB (3108236 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5c5399d9700867084fc59e2947b751582e32f920e4d8d3c2b728236c8e55aef8`  
		Last Modified: Wed, 02 Dec 2026 08:38:10 GMT  
		Size: 17.5 KB (17527 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:3d819e6c4adf517dec2a693f9f3bbf494d2e73d837ffdb6241030b76b0c51383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **254.8 MB (254847857 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a8b92bb2c97c5d48e8989929d57c8f228a14a9f5dffa6234139498d01ef52bc`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:43:16 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-21-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:43:16 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:43:16 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 02 Dec 2026 08:43:16 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:43:16 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:43:16 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:43:16 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:43:16 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:43:16 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:43:16 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:43:16 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:43:16 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:43:16 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:43:16 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:43:16 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0813fda1a066fba2ca080d9b3542687c81ec1a793c522039f84d13faf9156b73`  
		Last Modified: Wed, 02 Dec 2026 08:43:40 GMT  
		Size: 215.3 MB (215297544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a92e198861cdf169ef630f9d4c4fad4584eb6e145834cf7253823904244aa985`  
		Last Modified: Wed, 02 Dec 2026 08:43:37 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb4801a5850e9bb1a55bd3687649daef66f3c67405d889a79297386e01e3ff2`  
		Last Modified: Wed, 02 Dec 2026 08:43:36 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87e65dd2c0040bcaaab7f7235f71309472ef70e1015630533a1cbddb72186193`  
		Last Modified: Wed, 02 Dec 2026 08:43:36 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:30224378cd88dcaf274cfe7e1947df63081c5a1f482a2e25787792cba9db8d6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3125588 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3025461fd9a311ede524f3fdaa6dbdfc513ec382ea2b643b083733bd23c5527`

```dockerfile
```

-	Layers:
	-	`sha256:52430af377b59f67c5051447fae8fc6c3b41b9895f2fcb9cd5e7267147a5d9fa`  
		Last Modified: Wed, 02 Dec 2026 08:43:36 GMT  
		Size: 3.1 MB (3107891 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:987574bdfdf26273fc63398fa14463fd01f33412556725a669f0ba0a0468bb90`  
		Last Modified: Wed, 02 Dec 2026 08:43:36 GMT  
		Size: 17.7 KB (17697 bytes)  
		MIME: application/vnd.in-toto+json
