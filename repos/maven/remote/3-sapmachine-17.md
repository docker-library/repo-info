## `maven:3-sapmachine-17`

```console
$ docker pull maven@sha256:ab856631dd8e96199f70c70628ba00f13e3c234105b748df8225c4d009a7695d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-sapmachine-17` - linux; amd64

```console
$ docker pull maven@sha256:b61d012ce8ff6b599e4875d1d345f26bb47b6c547741309a7e4191f6ee3eaa16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.3 MB (272271778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad13b51860c775c0f55f02a58f85dd8a772c70eea1a027730c2acc69977f57e7`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:02:21 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jdk=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:02:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 16 Dec 2026 03:02:21 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 06:17:23 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:17:23 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:17:23 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:23 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:23 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:17:23 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:17:23 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:17:23 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:17:23 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:17:23 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:17:23 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:17:23 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:17:23 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44582e75451d789d1b246bd466fde4ba2f801191aa5124b119ea15e815d6317b`  
		Last Modified: Wed, 16 Dec 2026 03:03:09 GMT  
		Size: 205.3 MB (205257351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:647558de7449d0c1dc6c3dfec475f57c5d284ade348c2eeffcd65c5006443dca`  
		Last Modified: Wed, 16 Dec 2026 06:18:01 GMT  
		Size: 27.9 MB (27866327 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6b492a05a76bdc4126dbdb6f7b07f9ecaa7154cd6bdc40d064be8252061bf7a`  
		Last Modified: Wed, 16 Dec 2026 06:18:01 GMT  
		Size: 9.4 MB (9351272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:224a89a582c5cd3a26a041ab90e57247ca0fc19813d674559150429948abf820`  
		Last Modified: Wed, 16 Dec 2026 06:18:00 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eef029fc11ca9fe797e4612bdc4aacc4b2cc3c6e4fbdf17b379b2697afe2c43`  
		Last Modified: Wed, 16 Dec 2026 06:17:59 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-17` - unknown; unknown

```console
$ docker pull maven@sha256:4f6d456539d77011234538d2082d7cf59226e848e6d72e0d6854ed348b278971
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4370799 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:982c9877ade6ab1b233a8680e6e74013dd79f4ba69eaa49c64c37adaaaed0d37`

```dockerfile
```

-	Layers:
	-	`sha256:6ebe5070e184ff37ee6222d4845d9d27cdbced432fba20af279031ee3fe1682c`  
		Last Modified: Wed, 16 Dec 2026 06:18:00 GMT  
		Size: 4.4 MB (4356132 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:990f587ce4f81f4bc0d6942b05f21b013ebd80d45c1784bd7a4412d73c6e9f5e`  
		Last Modified: Wed, 16 Dec 2026 06:18:00 GMT  
		Size: 14.7 KB (14667 bytes)  
		MIME: application/vnd.in-toto+json
