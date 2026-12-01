## `maven:3-sapmachine-17`

```console
$ docker pull maven@sha256:fd30a4296b4ff2bd84230459d112d3bfcab3e2e9d2fb25e8f17cc0129ed01c04
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-sapmachine-17` - linux; amd64

```console
$ docker pull maven@sha256:182d54cf16f0dcfa7bc11d1f0ce1c846db1414c4d479d1151da9c868331df43d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.8 MB (269812064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a91ec4d12088febd44f509b99f4df83928ef332417f1a19b8da532de386c21c8`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Tue, 10 Nov 2026 18:35:15 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:35:15 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:35:15 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:35:17 GMT
ADD file:54dafd97985c3ec227e2c96be9290657cf2ab456885b5fc8a24c9278bca65e60 in / 
# Tue, 10 Nov 2026 18:35:18 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:34:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jdk=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:34:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Fri, 20 Nov 2026 03:34:04 GMT
CMD ["jshell"]
# Mon, 30 Nov 2026 22:39:04 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:39:04 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:39:04 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:39:04 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:39:04 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:39:04 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:39:04 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:39:04 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:39:04 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:39:04 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:39:04 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:39:04 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:39:04 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:8e8df94085bf9af8de500d2042195f1819a4c381b7f3be2a6b920cab65039050`  
		Last Modified: Tue, 10 Nov 2026 20:09:19 GMT  
		Size: 29.8 MB (29793297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dadd4332cc9f8f5967702632efcd1158a7cca76239fa9ec705ac091d8658014e`  
		Last Modified: Fri, 20 Nov 2026 03:34:25 GMT  
		Size: 205.2 MB (205239721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dead7cc1206857a4c3e7d92bcde8b6fe1e29b7b282fa549eb16a65e0f43b8c6`  
		Last Modified: Mon, 30 Nov 2026 22:39:18 GMT  
		Size: 25.4 MB (25426762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecca0031f329c326aaa324001c89f22d6fb97b1c57cc20266c839e9063637e93`  
		Last Modified: Mon, 30 Nov 2026 22:39:18 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b96544aabd4b4cac9cf3c71ba800ab0f1588184faf8c418263f6e41db2aedac`  
		Last Modified: Mon, 30 Nov 2026 22:39:17 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7afaa4b98a2164020110cfc36a8052e2645559990ca9b80fc7b02f65ab17581`  
		Last Modified: Mon, 30 Nov 2026 22:39:17 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-17` - unknown; unknown

```console
$ docker pull maven@sha256:dcb1e922a493f63385239c4c2c9b648402b80a23c0d5119c6125db687c92ced0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4314148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ce08e16200f514e4964ee428f89b87904bbddce2f84ffab93ea67bd58b3e08e`

```dockerfile
```

-	Layers:
	-	`sha256:43e3c85a3d1ada660ded166ab00e7ae76beef490edc01076e1c622c26f6f1dbd`  
		Last Modified: Mon, 30 Nov 2026 22:39:18 GMT  
		Size: 4.3 MB (4299481 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e281300d39c5a999975cda2912d8b5e80366ad7d7836f099d8b4104b85570e55`  
		Last Modified: Mon, 30 Nov 2026 22:39:17 GMT  
		Size: 14.7 KB (14667 bytes)  
		MIME: application/vnd.in-toto+json
