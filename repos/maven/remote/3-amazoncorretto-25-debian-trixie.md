## `maven:3-amazoncorretto-25-debian-trixie`

```console
$ docker pull maven@sha256:d5b1f68754ec95fe8857a414eb1a60f3be61f69fde3ee5863a0fe510aa4d2d85
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:d6a38f1d239d92156f49950bd0781ba60c8772b20414d11e31a14d91f594267a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.8 MB (277823402 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bb2e36adb7cc43902ad32aa428494ec105ee06a75160faed8b403e3364c44d7`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:15:46 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-25-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:15:46 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:15:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 16 Dec 2026 06:15:46 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:15:46 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:46 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:46 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:15:46 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:15:46 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:15:46 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:15:46 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:15:46 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:15:46 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:15:46 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:15:46 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bedf2b39e2f5102ca733f5f0ecbcfe08c025487f1c9cbb746f4c0a26de916880`  
		Last Modified: Wed, 16 Dec 2026 06:16:37 GMT  
		Size: 238.6 MB (238628929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2855d3ff3a8dc118bbb282611b84bed6d396c63f06c4bd01f1eccc46ff3f0380`  
		Last Modified: Wed, 16 Dec 2026 06:16:30 GMT  
		Size: 9.4 MB (9351287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:482297c33073e548218528a262beebf9bc2bf259208396130b38d088e2f493b2`  
		Last Modified: Wed, 16 Dec 2026 06:16:30 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55bb94e4b5e8b7076ee0c00e60dca54e646bf4f00c3c1a53cb39b98ba3da71f1`  
		Last Modified: Wed, 16 Dec 2026 06:16:30 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:dc7988056a28bba57e6e593341530ed3b1c475ce05367ad6a0529a859bb4f666
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3184948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14ac5e08894d0abcc884386a58fcd79fd535ac1b0de99361272a878984b3b095`

```dockerfile
```

-	Layers:
	-	`sha256:0bb941805265359986da59aa74ce2dced0959f32a00b7aff382919bb3f92a689`  
		Last Modified: Wed, 16 Dec 2026 06:16:30 GMT  
		Size: 3.2 MB (3167419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fa69995a41d38086f42b9d19474bf84db09b91b20b84a0329a6892f5670b59a9`  
		Last Modified: Wed, 16 Dec 2026 06:16:30 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:1096983894a471442de9183e29eb0c767ddc70f244d46c6ead07c913277a57f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **276.3 MB (276252893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1729c99ee56bbe26842da0f6d6082cbc01ed0c5c4ca0bf10b692b5d511f2b72e`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:12:24 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-25-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:12:24 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:12:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 16 Dec 2026 06:12:24 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:12:24 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:12:24 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:12:24 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:12:24 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:12:24 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:12:24 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:12:24 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:12:24 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:12:24 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:12:24 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:12:24 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7d67f3abb4836e7608c980fd7fb513a7caf7b22848e68e972fa2780b475b981`  
		Last Modified: Wed, 16 Dec 2026 06:13:17 GMT  
		Size: 236.7 MB (236702582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dddfdd05afd77a47cf40b54fd664529db57a163b86d97ca4e12414fd5acb679`  
		Last Modified: Wed, 16 Dec 2026 06:13:13 GMT  
		Size: 9.4 MB (9351275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33b97a7ab705c9783963caa6ea050765e4804bdc6428e368226c95d79953b634`  
		Last Modified: Wed, 16 Dec 2026 06:13:12 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5079aa78520400ec550e4e41933a43838e3ff3bbb1904f3660524a219f88efb9`  
		Last Modified: Wed, 16 Dec 2026 06:13:12 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:d3c8658f05a39e80182702dea8d222b00dbef6e6f2e49c6df2178d87678b1b57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3184797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0ef769462e7aa11c240e9382746908a934cd0fc1bfb246c6554c1d9b403a8aa`

```dockerfile
```

-	Layers:
	-	`sha256:1863abd83c62d68882498cee1e631b4f832346ceaafd34018fe816b7afa1f208`  
		Last Modified: Wed, 16 Dec 2026 06:13:13 GMT  
		Size: 3.2 MB (3167099 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae893a70cf4f7796f6191220e2e91526933837b08ae17e367cc1aada52032feb`  
		Last Modified: Wed, 16 Dec 2026 06:13:12 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
