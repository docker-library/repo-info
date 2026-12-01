## `maven:3-amazoncorretto-11-debian-trixie`

```console
$ docker pull maven@sha256:e2f30336de0fc878135b9685b017bd27f76b766bb06df28b4faf21bfead3d186
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:d1c7d67242293645687ea37b10f2b800c7e3f941b1e43c9f36365c3ae6be86e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **242.0 MB (242037049 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da9ce0ec17b51cecf07e0aaf8d6870a20405d6c76fa31349ce879efc176bf0d5`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:37:19 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-11-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:37:19 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:37:19 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Mon, 30 Nov 2026 22:37:19 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:37:19 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:19 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:19 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:37:19 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:37:19 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:37:19 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:37:19 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:37:19 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:37:19 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:37:19 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:37:19 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:647ecf8eadfccc3f69c9acd29da4673a29037644d51606026c27bbbbd5b84f9c`  
		Last Modified: Mon, 30 Nov 2026 22:37:41 GMT  
		Size: 202.8 MB (202842591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ed1c5ddc8f45dc031d0878ecb8823795c78180ef61dd4cd14bf6ef0bc9008c7`  
		Last Modified: Mon, 30 Nov 2026 22:37:37 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c1fc65d7cc17e7d26a022ba986c7994fa8b5c234117f8bc13fbf6312bd2f039`  
		Last Modified: Mon, 30 Nov 2026 22:37:36 GMT  
		Size: 846.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa149bfe56a44e28e71729d919649fbe036a395e02a51501e01aa265919159f`  
		Last Modified: Mon, 30 Nov 2026 22:37:36 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:299f7b0f386089c16308223846ef966c3fb1ddb1adea1e6b026f91a87fde63ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3131011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6980838ae9270f49339ec3408f60223b3b36184fe853d37318b0c50fbc4bc546`

```dockerfile
```

-	Layers:
	-	`sha256:1e8b43f1be3806b0e80c4b9c7e7dd2541dff6a643397b4adf3beeafeb0e8ecc0`  
		Last Modified: Mon, 30 Nov 2026 22:37:36 GMT  
		Size: 3.1 MB (3113482 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db227f59a94a2f81ed2a3ab6e82e2cbbde67692f3726f09e1f50fe25dadd97e0`  
		Last Modified: Mon, 30 Nov 2026 22:37:36 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:d8395adb1a6635be17517bd5134706b00db57a693476588534c80057c8d4fb57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **239.5 MB (239464060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44741833045d72e8fdd0b21a3508dbed81f7bfebdf93030d701f05d43b146478`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:39:02 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-11-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 21:39:02 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 21:39:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Mon, 30 Nov 2026 21:39:02 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:39:02 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:39:02 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:39:02 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:39:02 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:39:02 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:39:02 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:39:02 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:39:02 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:39:02 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:39:02 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:39:02 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8af35733329ead2cc293a4fff377b1bb4324fe2d9fa83ca874030a6e9d1488ea`  
		Last Modified: Mon, 30 Nov 2026 21:39:26 GMT  
		Size: 199.9 MB (199913734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a52d4de23c4c02eec88065c7d477b745345b445ab478bac335f63a603861023c`  
		Last Modified: Mon, 30 Nov 2026 21:39:22 GMT  
		Size: 9.4 MB (9351290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6bd22ad706f1fbc787ae6b2b901f593b1889e0ae06bf5c4062e7150115622cd`  
		Last Modified: Mon, 30 Nov 2026 21:39:22 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a77747c239845dcf05c3d97c44ae74bd4d663ce97c19a508592c20efc53994dd`  
		Last Modified: Mon, 30 Nov 2026 21:39:22 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:5ab9e9dc43faee54c4a20d6d4d31120cf11e2edbc0fd9722fde8200747635292
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3131471 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a77094dc654737d6990ac07064a5e3985f6d01130f66b9c04b4f7f1fc9bcf06e`

```dockerfile
```

-	Layers:
	-	`sha256:05949b5243a19aba3f7f91aca1905cb8503cf4c774a4909de940572017126514`  
		Last Modified: Mon, 30 Nov 2026 21:39:22 GMT  
		Size: 3.1 MB (3113774 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab74f9b3a19f087ebe2f9bbee307806734087e55c286bc2c2b5648e872b7c032`  
		Last Modified: Mon, 30 Nov 2026 21:39:22 GMT  
		Size: 17.7 KB (17697 bytes)  
		MIME: application/vnd.in-toto+json
