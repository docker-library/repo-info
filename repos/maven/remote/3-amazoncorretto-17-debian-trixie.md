## `maven:3-amazoncorretto-17-debian-trixie`

```console
$ docker pull maven@sha256:e81f0f6ad60ab3f9a1d96a1291f5b0d64d424b175604b50f4e3dd512da3c1658
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:1e83dc2c9ee4963db0fc8b388bfe6a340843fb4d990b40c7ced8e4c466096c5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.2 MB (241168052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f3f1c460e80ce25a390c99322e6a13a067784d9139457d93ef8f4de3c68cac8`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:37:27 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-17-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:37:27 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:37:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Mon, 30 Nov 2026 22:37:27 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:37:27 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:27 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:27 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:37:27 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:37:27 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:37:27 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:37:27 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:37:27 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:37:27 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:37:27 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:37:27 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12192310c140f6645961d8d1efaa5cdf6b253610028883f9d3607081e85f471f`  
		Last Modified: Mon, 30 Nov 2026 22:37:49 GMT  
		Size: 202.0 MB (201973589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce96571320c0386db86c13e00ca156f2756d1dc4125b6cf58b3722cd350b8962`  
		Last Modified: Mon, 30 Nov 2026 22:37:45 GMT  
		Size: 9.4 MB (9351280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39a9dbca0b9263eb7ba550075cb01072736f9443d13ffabc75333aa84782c5d9`  
		Last Modified: Mon, 30 Nov 2026 22:37:44 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3db1adebbfec4179b746a2cce313af59f58aaab1e1640c4adcf5899097dac2c`  
		Last Modified: Mon, 30 Nov 2026 22:37:44 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:68fdb1c8475933674e010303c9e4d5b0ebc64e384710799ca0b01cddf20580dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3125862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57a579dcc12f7f3e7d0ac564766218fa66581ef99499696105a443000a2c6c7f`

```dockerfile
```

-	Layers:
	-	`sha256:d9f936bc7f524e427754a424709457b1714262d5eb61d2b0cab690dfddd6718b`  
		Last Modified: Mon, 30 Nov 2026 22:37:44 GMT  
		Size: 3.1 MB (3108333 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b9d2c214e8a8c5cea71e9f39149af78d8a2d6bebd13da5423b044f0b45e5d23a`  
		Last Modified: Mon, 30 Nov 2026 22:37:44 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:a6587182d221825b0ded580cb73179f6af98ed53053ff5465270da6408b13464
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.2 MB (240196710 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d10662bcadaa9f466faa958a13218a2c19b13e393d5075803997a85a3a3994a`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:38:59 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-17-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 21:38:59 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 21:38:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Mon, 30 Nov 2026 21:38:59 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:38:59 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:38:59 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:38:59 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:38:59 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:38:59 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:38:59 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:38:59 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:38:59 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:38:59 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:38:59 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:38:59 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fa316286e7ad76c55c178f1990f44114bbd9fd85a71a5af6d51d1bdbfedc26c`  
		Last Modified: Mon, 30 Nov 2026 21:39:23 GMT  
		Size: 200.6 MB (200646386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5327c56581602f9021e303b66b3e583494411ea9f8307375b37026d7b185c1f9`  
		Last Modified: Mon, 30 Nov 2026 21:39:20 GMT  
		Size: 9.4 MB (9351290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37381bdafe602eae03ea2d05101fdaa7d431295e6833aa171f99d2cdb0ecf910`  
		Last Modified: Mon, 30 Nov 2026 21:39:19 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4dbc6b88627fc9d356d41853010f88db6e9d8b14493c01a1f0e5b994dbee12`  
		Last Modified: Mon, 30 Nov 2026 21:39:19 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:128755e9008628eebda3f543859d7c2dedbf7b7fc50e13016fcd505eb66d27be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3125686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9e677306829b77e5eaad8d11f1ffda69d99ab6a08cc0abd26cc4aa318029ffb`

```dockerfile
```

-	Layers:
	-	`sha256:1d9ad21d89411fbf9a7ac77c343c444d4ef1bc6bf1f50ca0e58d1a0d3555ca1b`  
		Last Modified: Mon, 30 Nov 2026 21:39:19 GMT  
		Size: 3.1 MB (3107988 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ffe0fc0714b5743016f7fb123537ca278073a9e75dd80aed4c8cf735c9d37159`  
		Last Modified: Mon, 30 Nov 2026 21:39:19 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
