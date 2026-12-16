## `maven:3-amazoncorretto-27-debian-trixie`

```console
$ docker pull maven@sha256:f93fe8c36c53c93d649f3af1fa204aabc3b12e09c672398df4fc07257cb8c7d8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:5cb27ba91f02d70d7c0ab94716be08e97fde7865d51b173720cae97e6a92ee56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.0 MB (280047968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a8d9b3f9f83117586fc4e3118dc26249b2fe3d9763a23d852beeee3c3e4ac1c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:16:32 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-27-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:16:32 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:16:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Wed, 16 Dec 2026 06:16:32 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:16:32 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:32 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:32 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:16:32 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:16:32 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:16:32 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:16:32 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:16:32 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:16:32 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:16:32 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:16:32 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19717728ab8ba2d3b0a56f9c06b2081589a4aa795196e60bbee092f1eb771d06`  
		Last Modified: Wed, 16 Dec 2026 06:17:21 GMT  
		Size: 240.9 MB (240853500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a08177baa363aaecde93874b11ae0a754144633a6abaa7056c38c44ff77058f`  
		Last Modified: Wed, 16 Dec 2026 06:17:16 GMT  
		Size: 9.4 MB (9351287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4042b7fcc1e3d8725c609e0df997100f51defe9cc64f26c63f572389966116dc`  
		Last Modified: Wed, 16 Dec 2026 06:17:15 GMT  
		Size: 846.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffe72976007f91d52f04f83bafa3d11d73ab1e7273f7e0bcc35d9393fc983ce1`  
		Last Modified: Wed, 16 Dec 2026 06:17:15 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:f962cd0bb94ddecdd4d7f3bf266869f1e8847b563598826d66d4e7899b87b70c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3170512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e59c7b09da4d318c06d0ac4603dc8c1e0d1ecd4c5129df97242643cc585bd3f`

```dockerfile
```

-	Layers:
	-	`sha256:ce40d1b91392908abafd57683facff7fdbb87ae8d82647ff31a35c1fa7b0864f`  
		Last Modified: Wed, 16 Dec 2026 06:17:16 GMT  
		Size: 3.2 MB (3152983 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c19a1d00bb59da157103930f401c25b1ec6f457e20e907d8d4dc168e8bf24230`  
		Last Modified: Wed, 16 Dec 2026 06:17:15 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:275bb57a07f2cdcc8a91654b1c31c51e417ee0b930795b5632e89b78827aa390
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.5 MB (278511356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:957c98ac8adb1ab371c8de0b92332a341f04e003008f922df53d7543fe63e027`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 06:16:47 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-27-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:16:47 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 06:16:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Wed, 16 Dec 2026 06:16:47 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:16:47 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:47 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:47 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:16:47 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:16:47 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:16:47 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:16:47 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:16:47 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:16:47 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:16:47 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:16:47 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:369c7059383bf108590c7182d1e6474c928276a506b0b9c3de3bec2895ae05de`  
		Last Modified: Wed, 16 Dec 2026 06:17:39 GMT  
		Size: 239.0 MB (238961045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79cd3cd7821c166337a53e590fb097fc1406d93c8d18794808e2cad7e47c6b65`  
		Last Modified: Wed, 16 Dec 2026 06:17:34 GMT  
		Size: 9.4 MB (9351275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:660369b6363470a4876c1aba599045686ee1315d981224c4086cedf0ecb7727f`  
		Last Modified: Wed, 16 Dec 2026 06:17:34 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf7616384b022c93186559701f2258b47ca83920e52a90220ac5b8227c4494cd`  
		Last Modified: Wed, 16 Dec 2026 06:17:34 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:3cb1495ca6d95911410cdec3135d67714a66939d5f40e836b350fc7e62f2a291
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3170360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51b11ed4b4181d7b21f8101d412c03df0bb638d41b91c2a0a21359d74d0ca3d5`

```dockerfile
```

-	Layers:
	-	`sha256:d94f750a07ebbebb90bf83934e67d540fd6c170c36847409d604c373a9669058`  
		Last Modified: Wed, 16 Dec 2026 06:17:34 GMT  
		Size: 3.2 MB (3152663 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:13e2f1f1ff401abdaeb8dd4a030a30a254d79873aef4fbcafd28d95b272d5b3a`  
		Last Modified: Wed, 16 Dec 2026 06:17:34 GMT  
		Size: 17.7 KB (17697 bytes)  
		MIME: application/vnd.in-toto+json
