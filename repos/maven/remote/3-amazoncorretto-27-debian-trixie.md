## `maven:3-amazoncorretto-27-debian-trixie`

```console
$ docker pull maven@sha256:2917ed1216e4442b5a8ac1fd8267293f0f7236425ec8c5c94ebb9604c3d31889
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:db91f8b74a3ac2ad53c9045c20f3fdfb7505397660fd11390d39e7cb247d549f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.1 MB (277072568 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47455a5297ad61dd0ad289b25695b392fc8a29c35dfe75967c277ff2f0752d79`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:38:45 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-27-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:38:45 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:38:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Wed, 02 Dec 2026 08:38:45 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:38:45 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:45 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:45 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:38:45 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:38:45 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:38:45 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:38:45 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:38:45 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:38:45 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:38:45 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:38:45 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:291708d0352b7d4792122993787103bc8fa0e9138e11c0d9d86967b029cb5edf`  
		Last Modified: Wed, 02 Dec 2026 08:39:11 GMT  
		Size: 237.9 MB (237878106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd3d9b0b7b881edc692207b0e204091f5a4e892e78076b0a05c299fdb7a93be`  
		Last Modified: Wed, 02 Dec 2026 08:39:06 GMT  
		Size: 9.4 MB (9351280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c89f7c82ff8c739bb82c01b837781eafa05e9599ebadb6dbc772833d3fd5fec3`  
		Last Modified: Wed, 02 Dec 2026 08:39:06 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e7678ff151a15f80909585dae5dff6c863b1ada86ad7e2ecdb6d770ad8b567c`  
		Last Modified: Wed, 02 Dec 2026 08:39:06 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:3062315624e5341f22e2b655efddf6533a99379e590c9ed108e11fa95ce09780
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3120426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5dbfe30da1949893958f15f633576195a37209e3fa63ac0e2d59bd46a821390d`

```dockerfile
```

-	Layers:
	-	`sha256:ea2183ccd417a1220ab807a3bd9a3d8125c7092027f99e8f8350ef9cadd3a5d2`  
		Last Modified: Wed, 02 Dec 2026 08:39:06 GMT  
		Size: 3.1 MB (3102898 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b1e9f7b47827dfe44ab7e7f0f649a38ada11044ff1511bbd086103d34391f4c`  
		Last Modified: Wed, 02 Dec 2026 08:39:06 GMT  
		Size: 17.5 KB (17528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:ffab01bc4727afc344bd5fa303ed803f1b42726a8ce0821f724a780c7e50faab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.2 MB (275168659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b94429fd987300ca39a32dd577674609c01096b5b5f9070be4d811acf255f08`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:44:17 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-27-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:44:17 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:44:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Wed, 02 Dec 2026 08:44:17 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:44:17 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:17 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:17 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:44:17 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:44:17 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:44:17 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:44:17 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:44:17 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:44:17 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:44:17 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:44:17 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10a5df5737f8f5b334df5beafe4f279298149d2a67db73b2e0ea24c172a0ba6f`  
		Last Modified: Wed, 02 Dec 2026 08:44:43 GMT  
		Size: 235.6 MB (235618348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:486c2eff570e9601e05b72200c6cbfa26bf4310f9ad19c27dfe05adc4283f3a7`  
		Last Modified: Wed, 02 Dec 2026 08:44:39 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1ae26289a10dc9cf959426c974afcac9c7ecd6d7c84ed4e4a3832d685fb6703`  
		Last Modified: Wed, 02 Dec 2026 08:44:38 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d1738ebe6303151ad16fe0597f107f8704d121a554aa3173cca94cc44c98b24`  
		Last Modified: Wed, 02 Dec 2026 08:44:38 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:8f63b196df0c77548b90213bb64f4dfbe8594cff19ab81313831d1596fff6b02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3120248 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:302a0eb5cef7b3e4fdae9ea16e533df3edea752b8c1d0ebd5aca0a3d24a5db77`

```dockerfile
```

-	Layers:
	-	`sha256:f5eba64a60bba633d5e8e16d7f5b776c1daa06391b9d22475610ccb71ed560ec`  
		Last Modified: Wed, 02 Dec 2026 08:44:38 GMT  
		Size: 3.1 MB (3102550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e945ab6379767e1765f74f1bf70e24761e04c7c987d70a589348db26ec50938`  
		Last Modified: Wed, 02 Dec 2026 08:44:38 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
