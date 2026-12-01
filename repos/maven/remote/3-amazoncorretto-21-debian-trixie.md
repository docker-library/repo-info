## `maven:3-amazoncorretto-21-debian-trixie`

```console
$ docker pull maven@sha256:be6047e93ad78a084e14123a23c018d074f558637d3a3ad47f86aa1350608e0a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:8b910c617f5e16bb3b94cc9db355ab658d156b6ed60122029e9646c38c9b280a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **256.3 MB (256346180 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f057ee64c9e3561630dfce6135d62264009aaac8264a2fe2c127c4f1ed3d0472`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:37:44 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-21-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:37:44 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:37:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Mon, 30 Nov 2026 22:37:44 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:37:44 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:44 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:44 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:37:44 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:37:44 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:37:44 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:37:44 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:37:44 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:37:44 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:37:44 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:37:44 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e3d05a17edd199594da7cc245ee55ca18448af6b3fbe48f522fd7645ee3363`  
		Last Modified: Mon, 30 Nov 2026 22:38:07 GMT  
		Size: 217.2 MB (217151719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12e420d672f0d0b69e5d23a90b65b8fabbae7d51a6e42a8e3112b763a8a6c7a2`  
		Last Modified: Mon, 30 Nov 2026 22:38:03 GMT  
		Size: 9.4 MB (9351280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ab8a095fa30ef89b684e0351c01d080349951215b43d68ebefe2ceadf821331`  
		Last Modified: Mon, 30 Nov 2026 22:38:02 GMT  
		Size: 846.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f26fc6ab270dbaa48a93647896831db5bb8b289900a6a1b5407cbc7b679439bb`  
		Last Modified: Mon, 30 Nov 2026 22:38:02 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:2a173ce71faa7f2088f52f0893506c72133a6eb9172562efb5cdf72f2b670710
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3125764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:069e2e7704b8e9a3215f33ca177e4e2b7847b67b306c6cf13fa54d5bfc16508e`

```dockerfile
```

-	Layers:
	-	`sha256:b1a3a3fc207023cf830267833f124b687ce28959d4c47c423d2cf4474327b895`  
		Last Modified: Mon, 30 Nov 2026 22:38:02 GMT  
		Size: 3.1 MB (3108236 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7690452ccf4c0f91201711213aa072033afc8c80c78905eb976b7ba7f0f0adc7`  
		Last Modified: Mon, 30 Nov 2026 22:38:02 GMT  
		Size: 17.5 KB (17528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:4cea3736944b5b8e578d7fe69d4db8a00da2db6133b27af4233c4c8a1f45c767
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **254.8 MB (254847856 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f91a2cddd69c37b99f3c62a43d6a0c0eb1ea2c4cf0da7d4f5023a5573122be28`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:39:19 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-21-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 21:39:20 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 21:39:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Mon, 30 Nov 2026 21:39:20 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:39:20 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:39:20 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:39:20 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:39:20 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:39:20 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:39:20 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:39:20 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:39:20 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:39:20 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:39:20 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:39:20 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d9438afd0b85ad3554c7d6942e0683607f1e8980dae4c70c6ec4fdf49649310`  
		Last Modified: Mon, 30 Nov 2026 21:39:45 GMT  
		Size: 215.3 MB (215297518 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cda2f9996c328fb28f067578b8f485c3ed73b913b6ad03cbb47209e355072129`  
		Last Modified: Mon, 30 Nov 2026 21:39:41 GMT  
		Size: 9.4 MB (9351304 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cac8f04784f46077e58692e1d7814a8ee411972103f802920a27d90ee8c11b7b`  
		Last Modified: Mon, 30 Nov 2026 21:39:40 GMT  
		Size: 846.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8be8eebaf7cb110bd296b4aa0b0464b91a46925cdc40e5a5419754c6e43c0c97`  
		Last Modified: Mon, 30 Nov 2026 21:39:40 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:455946806d7ac07ed63a17934d6091f4827fb7a9b7112d1d9bfde4df846bf6e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3125589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75dc8b2f95430c0a2548178ff959b22f8632735410a56e2fe54ee4543191c688`

```dockerfile
```

-	Layers:
	-	`sha256:6aba2f63cc115e89a47ed129a3314b5fbdb4ffd2efcaf91c72b975171f3341fa`  
		Last Modified: Mon, 30 Nov 2026 21:39:40 GMT  
		Size: 3.1 MB (3107891 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a03db67abcd2cdc91133925764a72c193f28715bdc8456a4b3478783a387bdc`  
		Last Modified: Mon, 30 Nov 2026 21:39:40 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
