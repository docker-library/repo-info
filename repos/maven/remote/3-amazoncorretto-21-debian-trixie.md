## `maven:3-amazoncorretto-21-debian-trixie`

```console
$ docker pull maven@sha256:c9a308d73ddb37c93ca6609427b20efbb6a14e75cdcaa006bf2962900418f8ba
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:659e8ed3a5ccd7977050ac931992897fd65ffcc43f6f3886434ba1df59812504
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259372157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:248c70b85e974a459c7a46978bc5f612f61a0b8351513dcf6eaac62b975fdd80`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:12:40 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-21-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:12:40 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:12:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Thu, 17 Dec 2026 02:12:40 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:12:40 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:40 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:40 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:12:40 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:12:40 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:12:40 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:12:41 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:12:41 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:12:41 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:12:41 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:12:41 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72e8815d247e547d3f6b4930d0adbeb38ae2a5f2a225741c3b7ee1bc1cf82bfe`  
		Last Modified: Thu, 17 Dec 2026 02:13:30 GMT  
		Size: 220.1 MB (220127481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:062cc898f68db9d0662198f6cae0525b4476d49a5fd8525d1a41d6fd5a85156b`  
		Last Modified: Thu, 17 Dec 2026 02:13:26 GMT  
		Size: 9.4 MB (9401466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab6caa5c9c20783f686059575a9089f354231a3c374f61826197d4bd85420871`  
		Last Modified: Thu, 17 Dec 2026 02:13:26 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81dad07917adaf07a07ce2ff8a0777e7b6dec253dc08bbfdc740994a6d25933f`  
		Last Modified: Thu, 17 Dec 2026 02:13:26 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:d8f423a33d2c8dcccf828be2eec085b4d9b43819972ff63130cca82977ec0909
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:835c1c35bad9a87e0fc76b15759a5a5214268037bcd323263eab2205b61b7fc2`

```dockerfile
```

-	Layers:
	-	`sha256:59c170d72323547b2feff5fe2239f679d6c303d5dc828af09b5e4300c55e3bba`  
		Last Modified: Thu, 17 Dec 2026 02:13:26 GMT  
		Size: 3.2 MB (3158333 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:56ea19f4e875c25cd325178a3f4b9405577b6167fa5c4113c59a2ed07f7b09c5`  
		Last Modified: Thu, 17 Dec 2026 02:13:26 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:a14403714959cef74678b2b3a0c3d49a13c0f74da0c3351f47a8369a759039a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.2 MB (258238150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2154777cc6fbbfa1f1dcee56261fbbb1bd4ef7acf402f7ece2aa66c7b8ba53b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:12:15 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-21-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:12:15 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:12:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Thu, 17 Dec 2026 02:12:15 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:12:15 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:15 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:15 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:12:15 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:12:15 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:12:15 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:12:15 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:12:15 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:12:15 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:12:15 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:12:15 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb10a2a5e4827b88c8a1a8c24f30fa5f2de337140b353f6961c49e729bd20a40`  
		Last Modified: Thu, 17 Dec 2026 02:13:12 GMT  
		Size: 218.6 MB (218637614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9b9eac5bcede9e25456964d28568ab1fe9414a00779c339a3fb055a1545bb31`  
		Last Modified: Thu, 17 Dec 2026 02:13:08 GMT  
		Size: 9.4 MB (9401472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:706e36b43f3db58ecf6f13abbaf2f37ca61cdbcd26cf0a3d622b9dd331f952e5`  
		Last Modified: Thu, 17 Dec 2026 02:13:07 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de1bfcc70734889fbaee5cef362fa3d86c95cc55f8bc2696dd2bb28a1de8183`  
		Last Modified: Thu, 17 Dec 2026 02:13:07 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:da72f9b87f4e6e274f7649043cc14100b1a5ec8256849aae46b6c369b0b768d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ee2f7317e5cddb8a71aa1b9593a64d7f26f5a5ea5e78fd67d6970ae2a7ea357`

```dockerfile
```

-	Layers:
	-	`sha256:73f11f8d1d31816c3b1983230a834de356f4e4f3d7fa8d65a541bc2fe5b10648`  
		Last Modified: Thu, 17 Dec 2026 02:13:07 GMT  
		Size: 3.2 MB (3158016 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5fe355fe3ab623bb7084376fe265d0a30ac05d57b1e06463069d329354c97864`  
		Last Modified: Thu, 17 Dec 2026 02:13:07 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
