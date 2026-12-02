## `maven:3-amazoncorretto-25-debian-trixie`

```console
$ docker pull maven@sha256:336e66706618891acbda5e38b7c4ac03fd0d1dcb43d3b0835f50c07986db3a54
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:a17a5176c0d9f828cc02741e5b414566ea683f86a9a6d6c9d5188cac3a32c215
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.8 MB (274846674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80b7e500f136103fc28cbef48c8caaec445ed8f1a3b14204b6bea74fa045ad4f`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:38:22 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-25-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:38:22 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:38:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 02 Dec 2026 08:38:22 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:38:22 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:22 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:22 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:38:22 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:38:22 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:38:22 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:38:22 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:38:22 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:38:22 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:38:22 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:38:22 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e823914b6ad700199dd5a00ea1e354815f3fb12bf89c9c5eed954a57b366996d`  
		Last Modified: Wed, 02 Dec 2026 08:38:47 GMT  
		Size: 235.7 MB (235652217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd92aabce0c08b33ec30a2c45c89395a67d95b6fbdab1bdec1746f3418666285`  
		Last Modified: Wed, 02 Dec 2026 08:38:42 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fb819ff0b3d2d2fbdafbc4db2f4eb3c6ee4b33da7885bb5d24091ac21b317f4`  
		Last Modified: Wed, 02 Dec 2026 08:38:41 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75724e9d0d269725f3e98cfd563ded3a454d41cdca4e127e3e939a1f4cebec1a`  
		Last Modified: Wed, 02 Dec 2026 08:38:41 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:a309c626aa464884e9c1c17162e80d6cf62583e5a10b777d22b442ecfb70574f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3134863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e157c3375179add7809b8ceccb32b79eb87c7d1e3e1de8877692349f44762470`

```dockerfile
```

-	Layers:
	-	`sha256:7a71a395de6d0133d60b235fb9cad5851548a258a7fbfc8ccbf30e9424d1213a`  
		Last Modified: Wed, 02 Dec 2026 08:38:42 GMT  
		Size: 3.1 MB (3117334 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2adf24ce189dc3a13b9788bf57dc3fe1f278a50b5e9dbd83d8e77c24ba236ef8`  
		Last Modified: Wed, 02 Dec 2026 08:38:41 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:52196dea4ad6ec31a1a91a3dbc654f0c9edac8d75c2f6e199a98e7a4a8cd5012
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.9 MB (272909370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b2839f501c0bd37fb267249289c0040758fdce22d6c4369dfb48718523144f1`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:43:43 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-25-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:43:43 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:43:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 02 Dec 2026 08:43:43 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:43:43 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:43:43 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:43:43 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:43:43 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:43:43 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:43:43 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:43:44 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:43:44 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:43:44 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:43:44 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:43:44 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7be77a3bbea8d18501d7c7d582e5a82119526cbc0b7cfcca5443b762c3bd975c`  
		Last Modified: Wed, 02 Dec 2026 08:44:10 GMT  
		Size: 233.4 MB (233359055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:251b12228d8886b85cdf9964d336480fecd5743c177dc65858b5e54cdd817487`  
		Last Modified: Wed, 02 Dec 2026 08:44:05 GMT  
		Size: 9.4 MB (9351282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5720e80834dc86fa9d49158072eda2ef945eec59dce7136b8090c7c7aea5bf4c`  
		Last Modified: Wed, 02 Dec 2026 08:44:05 GMT  
		Size: 846.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a590cb098c6446e118a484844fdba2aa3eeefab94f3ce41bb4eded58dc13c4ed`  
		Last Modified: Wed, 02 Dec 2026 08:44:05 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:940593fead9aadec8da35ad7aefb5bc003ce4423707297cb648cbd301803e4da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3134684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dfe6b5c67474e12a92c77c29e697d9749aa008a0fba8de66a5e2c29effb88cf1`

```dockerfile
```

-	Layers:
	-	`sha256:5b6171a2d8b13c620aa6b0d48fb58676149a48ca254e8b67f635997ac8a4b6ea`  
		Last Modified: Wed, 02 Dec 2026 08:44:05 GMT  
		Size: 3.1 MB (3116986 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:22a248786adfeeb143c62f395fa5389df8ce325c25da0b13bfaf5cd4b4c3832a`  
		Last Modified: Wed, 02 Dec 2026 08:44:05 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
