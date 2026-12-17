## `maven:3-amazoncorretto-27-debian-trixie`

```console
$ docker pull maven@sha256:70094826deeb5580447ccd583bc8eb6097edd391914b175d440123497982a044
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:52c704e6a81dfd9befd8fe35bc7bef84397385c842e203b05ca030b9200c70d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.1 MB (280098363 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:680fcd07b4bd03b79b4ca37f7c4705148a454af00e28bd33ae6ad49076f56da3`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:13:58 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-27-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:13:58 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:13:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 17 Dec 2026 02:13:58 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:13:58 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:58 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:58 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:13:58 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:13:58 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:13:58 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:13:58 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:13:58 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:13:58 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:13:58 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:13:58 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3996f5b4817ec2d896312717e09fe963ac48d9dd167a8137aafb12351ae82ed`  
		Last Modified: Thu, 17 Dec 2026 02:14:50 GMT  
		Size: 240.9 MB (240853668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f025e7c038391294102d11b688de9f8da623567686ba0cee2ad8472b83f13e7c`  
		Last Modified: Thu, 17 Dec 2026 02:14:45 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e4b45881aecabd88ccc02939963fe4b18c7f5b4629187affc76882e45fd3f7a`  
		Last Modified: Thu, 17 Dec 2026 02:14:45 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57779d9fc223183607e615bbf47b1e7ed2a307d559ba2bc338f9d565c8d98ac6`  
		Last Modified: Thu, 17 Dec 2026 02:14:45 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:2b36f93a2ac08a2c6cd07677b27621be79c190c13b4c73f56e6e28d95828de84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3170524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a7f8c65adda63bec3986b64d449111d1c84377696d9859c02fa4cc6ee53cf4f`

```dockerfile
```

-	Layers:
	-	`sha256:d9d19194de751ae7fca6561047e471e0b608bd28040c2e659d92c84213552eb2`  
		Last Modified: Thu, 17 Dec 2026 02:14:45 GMT  
		Size: 3.2 MB (3152995 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03e9eabaaaaae41e7a9eecdf4903298648e868606c4374c3949ec6efb9fb8a4c`  
		Last Modified: Thu, 17 Dec 2026 02:14:45 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:7bc22daf303ec9e5e659390b2c929e895348403f91c4e5ffad73b3215ee0af7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.6 MB (278561641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c73c53fe3600ef581f025b87430fac9339f0c45c60ce67cf379b81c12a994006`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:13:40 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-27-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:13:40 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:13:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 17 Dec 2026 02:13:40 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:13:40 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:40 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:40 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:13:40 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:13:40 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:13:40 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:13:40 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:13:40 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:13:40 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:13:40 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:13:40 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d3f582fb84e877f263907afb1220e9fee4971c04de233b20939e20ca0b3f18`  
		Last Modified: Thu, 17 Dec 2026 02:14:44 GMT  
		Size: 239.0 MB (238961096 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d48b34b30c7e67dedd7b34296f65c75605221cd189365950592fe982f0849a40`  
		Last Modified: Thu, 17 Dec 2026 02:14:40 GMT  
		Size: 9.4 MB (9401482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7577b039cf1e93a6585db6c64f8d76cc72c5969f99ef6c674f7e9e05bafde15c`  
		Last Modified: Thu, 17 Dec 2026 02:14:40 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25a2bc8d98bcf5da9ceaae143f5196be32a1ac1ade432f07a74b2f65bf4faf94`  
		Last Modified: Thu, 17 Dec 2026 02:14:40 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:6bbf2d07d3502ea374486969ab7034cca820a901c3ffbe0d516abe95b99e9456
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3170373 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28f0d1ee852742ac7b0ff4a029932d56e7aa8aabd17b4435fa9aed3c283b8fcc`

```dockerfile
```

-	Layers:
	-	`sha256:87d252521f08d1443a323abd09a2a844f34c7639917a153045b86bca62caa9e2`  
		Last Modified: Thu, 17 Dec 2026 02:14:40 GMT  
		Size: 3.2 MB (3152675 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5574d54726757abdcf58013211755c21fd9a95553f68657b047dc5acd657a87b`  
		Last Modified: Thu, 17 Dec 2026 02:14:40 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
