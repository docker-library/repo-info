## `maven:3-amazoncorretto-8-debian-trixie`

```console
$ docker pull maven@sha256:49f7d0007824130060b1b30c9d4f0fd33595d7657607c9c183d5e5993de63451
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:00e4de12f2f305da6948f0dd5aaee5565cd223b4eb7ffa531ec34c8f7a30f2d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.0 MB (148967839 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47f3e94ad2a48255907a14d78ed1923f77577d782d50879c04d2da44c39dc61c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:46 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-1.8.0-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:21:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
# Sat, 19 Dec 2026 03:21:46 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:21:46 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:21:46 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:21:46 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:21:46 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:21:46 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:21:46 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:21:46 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:21:46 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:21:46 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:21:46 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:21:46 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11eccf996ec8b3a0ae99c685cdebde61118d271309e2517a4e2cb97d41676827`  
		Last Modified: Sat, 19 Dec 2026 03:22:28 GMT  
		Size: 109.6 MB (109635494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cf3dec4fb1715dab3f57ab4e3607ef4b36019b5663bd33cc3dc3d0c78501c6e`  
		Last Modified: Sat, 19 Dec 2026 03:22:25 GMT  
		Size: 9.4 MB (9401499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52b97766418b92a0b4aeb8cff7d773849bd116005460a471a07fe4c433e92b54`  
		Last Modified: Sat, 19 Dec 2026 03:22:25 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b5a7c6841292df35ae95f9bb4af69538a66180ee4a94fef6b9af6d37d4116f2`  
		Last Modified: Sat, 19 Dec 2026 03:22:26 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:2977fc852b8161cde2ae28d137dd4d2753e05f1ac0cd99fd035ebc2b1453cec4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3046506 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2961c0a0ddd1efe2ef7f2ead71096f43f1fec7aa19721e34f0d6f626fb9ff5c4`

```dockerfile
```

-	Layers:
	-	`sha256:9d4efbfad9f0d7700c4cf93704c06c9000c2811d00ecc3193cc466b293347caa`  
		Last Modified: Sat, 19 Dec 2026 03:22:25 GMT  
		Size: 3.0 MB (3028970 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef1dc96cf74e1d51c3a19a51e37753de26d04c773b0bdc01fdaa74252402e513`  
		Last Modified: Sat, 19 Dec 2026 03:22:25 GMT  
		Size: 17.5 KB (17536 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:4137f63963a5c7607f433e8a047f616e37cbec618bb303e1fb294dd7385b18ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.1 MB (149118259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5121128b42c60a2afa900e72970b3c3e8a0a434308555806cdb2bc39fd30a227`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:31:14 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-1.8.0-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:31:14 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:31:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
# Sat, 19 Dec 2026 03:31:14 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:31:14 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:31:14 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:31:14 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:31:14 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:31:14 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:31:14 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:31:14 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:31:14 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:31:14 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:31:14 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:31:14 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a7b93b72fd310faa5c76ac802d5839f484dcd5da0f53c6a70d5fa68fd2bafed`  
		Last Modified: Sat, 19 Dec 2026 03:32:00 GMT  
		Size: 109.4 MB (109431441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f08c03027f2225022b213d124232e92671d07991a35be0cd5648c008cd2b2e59`  
		Last Modified: Sat, 19 Dec 2026 03:31:57 GMT  
		Size: 9.4 MB (9401497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9737adbbdb05af0dc412c3dd537a0e0774a9e78d90ac0aeb30db2109c197f937`  
		Last Modified: Sat, 19 Dec 2026 03:31:57 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe1b02d407113935031bac615491374e1b7acef598556d9c6cdc3137360b5942`  
		Last Modified: Sat, 19 Dec 2026 03:31:57 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:bcd39864a05e74e158c7d4ba841046dd7d8a6ca02af289adec046f257666fb24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3047076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb5412d3a2a47ed0c8ee80afd3590e6aef7806e25a05ce25410843da5e927b1e`

```dockerfile
```

-	Layers:
	-	`sha256:35f807e20e1a6d272e5aa6faff74686fae55c8b4df333702abd4c2b7274c3b94`  
		Last Modified: Sat, 19 Dec 2026 03:31:57 GMT  
		Size: 3.0 MB (3029370 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86ac3183ec40920fd8962ccd00064462b6b495c9b1ed96e2c02b70c32523ca49`  
		Last Modified: Sat, 19 Dec 2026 03:31:57 GMT  
		Size: 17.7 KB (17706 bytes)  
		MIME: application/vnd.in-toto+json
