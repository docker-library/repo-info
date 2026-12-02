## `maven:3-sapmachine-17`

```console
$ docker pull maven@sha256:046261a3e4aabfdf932feea410d9049565bb86f0ddc6a892d51257c2e909d161
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-sapmachine-17` - linux; amd64

```console
$ docker pull maven@sha256:dc7ce4aec144a832652d002620acd132bac04de04d75985f4ddf164cbae93014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.2 MB (272237339 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb808fe2cc811f605cfb1e3eef813e5597818c89a8f995dc7436b8928f59ac71`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:23:58 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jdk=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 02 Dec 2026 05:23:58 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:39:22 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:39:22 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:39:22 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:22 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:22 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:39:22 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:39:22 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:39:22 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:39:22 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:39:22 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:39:22 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:39:22 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:39:22 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebd81b433917563190d42408d5416aef282ec4b89b111e78c35fc7b241af3cd`  
		Last Modified: Wed, 02 Dec 2026 05:24:20 GMT  
		Size: 207.7 MB (207663507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:328a5cc2d053a6dd1d34310954c0015debfe602420250e4414963355e922f466`  
		Last Modified: Wed, 02 Dec 2026 08:39:35 GMT  
		Size: 25.4 MB (25427728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c4bf163922bbf43fbe9aed0b3deb561de22defac246ba06de694f5f5bea3b29`  
		Last Modified: Wed, 02 Dec 2026 08:39:35 GMT  
		Size: 9.4 MB (9351280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3efa2bd61e7f98001cbcb469dc9bac7b12854a3e85f0fcb02e27fcad6f1fd98e`  
		Last Modified: Wed, 02 Dec 2026 08:39:35 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1e8b25dc4d55381306a88c26387cff5c14c8329431f7fcc25088ba534abc550`  
		Last Modified: Wed, 02 Dec 2026 08:39:35 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-17` - unknown; unknown

```console
$ docker pull maven@sha256:666362d96c7fd72afde354905dbeb27450c6902dff6f82532474cdddc1d5ae42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4314182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44a248ad6e88e66228a6368228471f709e6a222461abe78579432484a214b3c4`

```dockerfile
```

-	Layers:
	-	`sha256:0a0c2e50c13622f6215adc749941bbadd6490a1cc708d7b6a3d564a01c33bbe7`  
		Last Modified: Wed, 02 Dec 2026 08:39:35 GMT  
		Size: 4.3 MB (4299515 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2565a3570e0de3940702072b001615961bec9e5bde224d870ca14a676d9eb30f`  
		Last Modified: Wed, 02 Dec 2026 08:39:35 GMT  
		Size: 14.7 KB (14667 bytes)  
		MIME: application/vnd.in-toto+json
