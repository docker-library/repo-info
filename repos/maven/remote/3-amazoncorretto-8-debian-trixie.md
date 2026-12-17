## `maven:3-amazoncorretto-8-debian-trixie`

```console
$ docker pull maven@sha256:0ec1b03770c820bc7782a0b872540ad92c1eb3026d8ecc939a4587163f9d90ee
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:0f8a87c068700eb67c40af78b75298d85c5540e7853dea6ddf18f7fd72561903
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.9 MB (151852680 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad939613b55c35bc6018f16ef8437c888dee75b4fb1c6cbb3b1064155c35c6bd`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:14:22 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-1.8.0-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:14:22 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:14:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
# Thu, 17 Dec 2026 02:14:22 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:14:22 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:22 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:22 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:14:22 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:14:22 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:14:22 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:14:22 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:14:22 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:14:22 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:14:22 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:14:22 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f006dbe8b975611c8333935e7d974a67d6698c31bee110f0261e31914d7c0062`  
		Last Modified: Thu, 17 Dec 2026 02:15:04 GMT  
		Size: 112.6 MB (112607986 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3db69ed3de95965c90698fde9e424195ecee90252477bf7da8bf657a6824099c`  
		Last Modified: Thu, 17 Dec 2026 02:15:01 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f03c6d34c74de30a42b832ed04d809d989f8a33317b29c4ff0816e2f27a64b5`  
		Last Modified: Thu, 17 Dec 2026 02:15:00 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbc15b12b00237ec2ed2b2c2fa93b87ee3e660e62326e6e8ad0ce974b81beb74`  
		Last Modified: Thu, 17 Dec 2026 02:15:00 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:efbd30d3143d8bacb78eacfef4bb7ad876df95014c5c8bee0c68afca042b801e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3046399 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b73620ec8f364eda39d65d56f566356ee92746a0bac2f5824c75ef2fb55126a4`

```dockerfile
```

-	Layers:
	-	`sha256:dc57d160db1f926d7301e4379d1e49455610d3f043414cdcaa8aca5677a1db1c`  
		Last Modified: Thu, 17 Dec 2026 02:15:00 GMT  
		Size: 3.0 MB (3028862 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f13a4251671acc99f19b54e450e7ec4d2f3e4a04979349c749653bac989379d`  
		Last Modified: Thu, 17 Dec 2026 02:15:00 GMT  
		Size: 17.5 KB (17537 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:c23799f7baa5fcc2d74a776bac152c70306fc8e079f13ffc9e14a4656af1e608
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **152.4 MB (152371830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca7c8cb2850b68bc46859df70f8c680942394634d2b42f6f98dddf6b2f295ad5`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:14:21 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-1.8.0-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:14:21 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:14:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
# Thu, 17 Dec 2026 02:14:21 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:14:21 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:21 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:21 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:14:21 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:14:21 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:14:21 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:14:22 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:14:22 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:14:22 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:14:22 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:14:22 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4cf1441ee4d4617d6567e8ad84def5da3ac2f3ebd8de7f0891f069fdb4bab6f`  
		Last Modified: Thu, 17 Dec 2026 02:15:06 GMT  
		Size: 112.8 MB (112771297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:839e2e1cb533b2ffbc58905a5834fce029e0fd7c4b4e9c275afedb036e39ef2e`  
		Last Modified: Thu, 17 Dec 2026 02:15:04 GMT  
		Size: 9.4 MB (9401471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a448a114636317d46a428183f28f9566cab964d7d5df42d349866b1c4a4c541`  
		Last Modified: Thu, 17 Dec 2026 02:15:04 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbc15b12b00237ec2ed2b2c2fa93b87ee3e660e62326e6e8ad0ce974b81beb74`  
		Last Modified: Thu, 17 Dec 2026 02:15:00 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:99f0f69a44a329ac074e29895560713573ceb7cbde2ad27a11a11380134698b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3046968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c0cafc2ed7325a7f18c35436b3f0c368713f18402702e20a1e3c9d104af8b49`

```dockerfile
```

-	Layers:
	-	`sha256:d1d223450c60ebbfce894941a7b5a9605bbd15b689c12c4cbad9a039244ba4e9`  
		Last Modified: Thu, 17 Dec 2026 02:15:04 GMT  
		Size: 3.0 MB (3029262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:314b4adf2c43273658938b1ff68ebd2971730deb13957a7eade1c82b04530a64`  
		Last Modified: Thu, 17 Dec 2026 02:15:04 GMT  
		Size: 17.7 KB (17706 bytes)  
		MIME: application/vnd.in-toto+json
