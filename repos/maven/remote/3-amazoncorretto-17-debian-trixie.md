## `maven:3-amazoncorretto-17-debian-trixie`

```console
$ docker pull maven@sha256:a6fe43e0cd78c159f788895bfb09ae2d3c0683770e41b69981625d5f3ee4008c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:3c32e489f0ad228a747f38618b4b717f039cd6c1d91f183fb849de534cfc1738
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.2 MB (244193739 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30388cd55d87b13df4123a32c9c9803044cd7ad5dfd0a46da030a443ff147f50`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:11:57 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-17-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:11:57 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:11:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 17 Dec 2026 02:11:57 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:57 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:57 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:57 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:57 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:57 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:57 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:57 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:57 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:57 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:57 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:57 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6bb1e3758a520ef02f897b2c1fb72da5f90604dc54dad0fe9459e4f695229be`  
		Last Modified: Thu, 17 Dec 2026 02:12:45 GMT  
		Size: 204.9 MB (204949059 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed5a7144b05bb462b0dc515861423cf7744e5ba371d1f71b3a65800168ff692`  
		Last Modified: Thu, 17 Dec 2026 02:12:41 GMT  
		Size: 9.4 MB (9401470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c2d2f0f6bb32b9842f3deef41c8244842cc188358a9173083f4ccd627c2c407`  
		Last Modified: Thu, 17 Dec 2026 02:12:41 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e61465c5ceec9228ca602f77a386186c9fdbf7bc69c796690f099445f5957cb8`  
		Last Modified: Thu, 17 Dec 2026 02:12:41 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:a7eecc05808a402f390146409a694fa3a2ed93bd349e255367ebd289791fbdb0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe456e19d8012666ff449d57d83be458a3a6de951bf8ca892009b44b6c1d6166`

```dockerfile
```

-	Layers:
	-	`sha256:55c2cff4067086f74eabf9adff7f0983f7df65cbada1ddf029cd4f3aa815d6b8`  
		Last Modified: Thu, 17 Dec 2026 02:12:41 GMT  
		Size: 3.2 MB (3158430 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09e4778d862701cdb032d10b8353fead99cca518b4d6c85970a50517043e0f56`  
		Last Modified: Thu, 17 Dec 2026 02:12:41 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:9c8368d5fd51cf1b0963f93db091f214b6896c6d6b796090285c7ce4a610a5b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.6 MB (243588202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ba7d1cc4ac16b391c3857e81db63b43067d9341d33a4ce7aea79d290a142796`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:11:43 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-17-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:11:43 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:11:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 17 Dec 2026 02:11:43 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:43 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:43 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:43 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:43 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:43 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:43 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:43 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:43 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:43 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:43 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:43 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcb2aa3652e81f8370632659a84130e7d1196076c55c9398cff83243758b5257`  
		Last Modified: Thu, 17 Dec 2026 02:12:31 GMT  
		Size: 204.0 MB (203987673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1a708d05f2631cf92e539909accdee6ebd2958d7aa0e810747882c2c7707d7d`  
		Last Modified: Thu, 17 Dec 2026 02:12:27 GMT  
		Size: 9.4 MB (9401465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0937dc08d3f02c2d966ed73d6f9dd509b9e3382b9ec9a4f362775c3e4f66b1a`  
		Last Modified: Thu, 17 Dec 2026 02:12:27 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a95d74ae73f7f34b57d15ae2f5f7e8baa6551d755391d342ff44fcf578eda65d`  
		Last Modified: Thu, 17 Dec 2026 02:12:27 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:c8f05cb592965d732e7b4c9f6e095a76f09230b53783752c13010a6a9dd429df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:329d5b2eb78ca03910a3bac11ac554401961a433988f1ae3d3c2cfd00a93249c`

```dockerfile
```

-	Layers:
	-	`sha256:48b889692151fb65e240864aeea464838b05489ec39bf082d20c6ccb54971cd8`  
		Last Modified: Thu, 17 Dec 2026 02:12:27 GMT  
		Size: 3.2 MB (3158113 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cda9b5f141efaefdda9a08a4a24c54c5906e60aa3b5ed485bcd71a3beee117c8`  
		Last Modified: Thu, 17 Dec 2026 02:12:27 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
