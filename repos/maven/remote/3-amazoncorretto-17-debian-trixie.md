## `maven:3-amazoncorretto-17-debian-trixie`

```console
$ docker pull maven@sha256:e98de50bba32c5e386c36f25ab1189550281f558712b78cbe6d1933b47646d13
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:c38d3ecb4e8cafcc5d3e0962f98405ddb23835c36933374e02290a034821a82b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.1 MB (244143657 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a88d72eb1cfc5a218d45165831ef230734d1d7a672b882ab1fe496a736268964`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:14:33 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-17-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:14:33 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:14:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 16 Dec 2026 06:14:33 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:33 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:33 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:33 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:33 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:33 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:33 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:33 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:33 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:33 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:33 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:33 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ccf166e79110ffaa6e1205dacb975e3f5107ce28a41807269f3d5cef25fd3ef`  
		Last Modified: Wed, 16 Dec 2026 06:15:18 GMT  
		Size: 204.9 MB (204949197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:868b812baaaaba960150d8cd3bfefd92f8d8643160063c7fe0e31abff5c8906d`  
		Last Modified: Wed, 16 Dec 2026 06:15:14 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71882533aebd57395bdf62a7bb8fd5a0ab12125bd1fcd821c542b5c46428d2e9`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b31c92807743a14f8f8c007b850c470c19ed408c704e726a3d1761de64643bd1`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:bcb99efc5f70021efc155109ea8aedf668f614eaa9405af8562dd83cdef0c79d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9977a0454c138c4cff295fdb8cda0eb335764fcb52501abb119958fa92c4897e`

```dockerfile
```

-	Layers:
	-	`sha256:23d372354775df677e2eb82b1c2c7a755b6a0d7ab1eda101a797337e295f10d6`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 3.2 MB (3158418 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9d4e411dc5c15432efdf861cb5b00dc6379ee46402bdbcfa513a1982288729b3`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 17.5 KB (17528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:016b9d6a25a4702c21c58e41317eb6d8d2f460a31b2add2c51d9607e622ae9b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.5 MB (243537928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:184c4b4d2bc41b0b57d758a4121801575d7c5277e4412ecfec4db5c762623e87`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:14:58 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-17-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:14:58 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:14:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 16 Dec 2026 06:14:58 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:58 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:58 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:58 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:58 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:58 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:58 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:58 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:58 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:58 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:58 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:58 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8847c75c64ea301f935b0d62655244f876ae4783d2cd2d995f2a323c8e0ab2e2`  
		Last Modified: Wed, 16 Dec 2026 06:16:07 GMT  
		Size: 204.0 MB (203987615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f1da8dffb9ccbf34709a4fe0f9e6f9224f4c094504932b41a27f4d98323655a`  
		Last Modified: Wed, 16 Dec 2026 06:16:02 GMT  
		Size: 9.4 MB (9351275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ce73cac7066d8e6051b5e66dfc96de1edb83bd70096dc2a50fa3a9bae1774e8`  
		Last Modified: Wed, 16 Dec 2026 06:16:02 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb2ecb7e4be8425eb38a8ec1360f959089dc0b4ad5643ef5dbb0e15faa08f9df`  
		Last Modified: Wed, 16 Dec 2026 06:16:02 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:f1fd58f767bcb5beaff2bb4baf44aab5f0458fb19fb104cbbbf32bb6de2f07a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175799 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c3abb63507bb7f3ad8683147ca401eeeec7ce6186b971cc53608a7a60676a83`

```dockerfile
```

-	Layers:
	-	`sha256:6b547408dcab35db83f3c9aae3a054e49cb8a6b8d09cef4e65053a1ad3608322`  
		Last Modified: Wed, 16 Dec 2026 06:16:02 GMT  
		Size: 3.2 MB (3158101 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20e1eed2b5c48b7cd2ac6817adec5626f49eba720bae8660df1372a8a9edcc4b`  
		Last Modified: Wed, 16 Dec 2026 06:16:02 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
