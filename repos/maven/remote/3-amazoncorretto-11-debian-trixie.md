## `maven:3-amazoncorretto-11-debian-trixie`

```console
$ docker pull maven@sha256:ed4e40efb8d28f9a63da0ffbc138895b73290aa29a1a407f2a4d0bba15910616
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:f936f1c537b32ea47ae62e45bc9032aefd3da473af625ad21bc159ae3a6b7122
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **242.0 MB (242037076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b7cee6024d13586f27efb32190c75d0c9f3d8b41d489e14c31255615edca808`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:37:25 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-11-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:37:25 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:37:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Wed, 02 Dec 2026 08:37:25 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:37:25 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:25 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:25 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:37:25 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:37:25 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:37:25 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:37:25 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:37:25 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:37:25 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:37:25 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:37:25 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e74e4f85a71766a4b560b3a6c917c324a307fb907da53a95a4f8e28228a98a4a`  
		Last Modified: Wed, 02 Dec 2026 08:37:47 GMT  
		Size: 202.8 MB (202842619 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f07e07752bc98417f871c9797305603d05bdbc2a2207eddcca89bb730d8b78d4`  
		Last Modified: Wed, 02 Dec 2026 08:37:43 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46453d1d95d978f4a51dfb4c5276243d2d6461882d509cdc8daa2c176b45c598`  
		Last Modified: Wed, 02 Dec 2026 08:37:43 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0145f91c88bcf0ab5d2ee30ed1f7c9674f321acef3bea38f6098d23748e54780`  
		Last Modified: Wed, 02 Dec 2026 08:37:43 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:2011fdb28d6322f9b8ee1ab4c620ba382e9580202df1a5fd6c187f6e8def381d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3131010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df367f434565f8f431e58a185c49882f0ac83267500e09a0d8497d94cf740f06`

```dockerfile
```

-	Layers:
	-	`sha256:7697487530a0e7fa87d8b16c2d01f06549a35a32d6e90eb9443821b04edb99d9`  
		Last Modified: Wed, 02 Dec 2026 08:37:43 GMT  
		Size: 3.1 MB (3113482 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68ac4cf6bc270e1e14783fce7baf317b4757b48e65a65fc238b64613a37393a0`  
		Last Modified: Wed, 02 Dec 2026 08:37:43 GMT  
		Size: 17.5 KB (17528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:cae954875a3e9a5595e540a0560024d7fff7cc4ce0448cda31541122b416b03d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **239.5 MB (239464167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d3fc4c2ab6d175941d91156844fca588a35ed5f866f68fe4053d9338f8359ba`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:42:43 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-11-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:42:44 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:42:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Wed, 02 Dec 2026 08:42:44 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:42:44 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:44 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:44 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:42:44 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:42:44 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:42:44 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:42:44 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:42:44 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:42:44 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:42:44 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:42:44 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:808648e8ee591278fd6485c873428787144d8bff966ad1b458ca9db96a72c652`  
		Last Modified: Wed, 02 Dec 2026 08:43:07 GMT  
		Size: 199.9 MB (199913858 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c2d11b2f772371aaa4c308241ea20c889e82e621b42872e1c90a860f50cf3c0`  
		Last Modified: Wed, 02 Dec 2026 08:43:03 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34b9511257cf006150d170ce9579db5bc4f2b94e1156b2a61c7a7d49e1dea17d`  
		Last Modified: Wed, 02 Dec 2026 08:43:02 GMT  
		Size: 846.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70db13235a2e098156c7f4c2413e42b19c58e9961d90aa1aacb744589cfd02ea`  
		Last Modified: Wed, 02 Dec 2026 08:43:02 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:3deea85f1665dde4a614b16467dbcce99715c726b27544d0413738e013b91d25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3131472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7a562a69720241e88e49dbf87d6a55cc93e495bd0019b03a0f3246afdecbac4`

```dockerfile
```

-	Layers:
	-	`sha256:8b8e83b5730ad3629b4066c7ba22f6ca2ac52cc8c135b3692986b02dcdf37202`  
		Last Modified: Wed, 02 Dec 2026 08:43:02 GMT  
		Size: 3.1 MB (3113774 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a5e7890830a63468881adf42eb7114610c49bb6d0c1a29c129408b542bd457e`  
		Last Modified: Wed, 02 Dec 2026 08:43:02 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
