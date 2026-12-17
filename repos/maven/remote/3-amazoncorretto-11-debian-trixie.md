## `maven:3-amazoncorretto-11-debian-trixie`

```console
$ docker pull maven@sha256:12d93fef97df219025dacfe96c016ee36b2422a94fcbc49b05cbd4f2f2e9af23
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:10205b71a3ccee4dfaa52e0e8cfe59a22c840e3e1c9e7f4aa7d20a7bbd45ce0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.1 MB (245062626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e646b407113407c27485d19977f822dd1786594bc603adb31da6aaa2debe05f2`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:11:41 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-11-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:11:41 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:11:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Thu, 17 Dec 2026 02:11:41 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:41 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:41 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:41 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:41 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:41 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:41 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:41 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:41 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:41 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:41 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:41 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc6b179359d30b8d1c9847206b576e5da13b1226dfe854b9662a8416533669e5`  
		Last Modified: Thu, 17 Dec 2026 02:12:24 GMT  
		Size: 205.8 MB (205817951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b7c73664d162a27acf098a72537bf027802ec35d22b87e7ff878a4d678b477f`  
		Last Modified: Thu, 17 Dec 2026 02:12:20 GMT  
		Size: 9.4 MB (9401466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91a7c7582099c9eb9687fdb1da1c22faaddb07e74ac3088e4edbfe8b00df0656`  
		Last Modified: Thu, 17 Dec 2026 02:12:20 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9489d869e7e21532f2eddffd44f29fa965f080a726a6d3851fb3d0b42990cf99`  
		Last Modified: Thu, 17 Dec 2026 02:12:20 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:b8c36cc7acefa3c9c060fd50a4ea4c086a3470d0545f6411e7da4068a6907492
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3181108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b48db5980f3a9978c0a975f4bdac57856f96ac6f3c96f346c838821aabee9a69`

```dockerfile
```

-	Layers:
	-	`sha256:5e3d373789b759a34ef14078d09c7e24b4df8c0904af12dcb04cb0bb5db6b049`  
		Last Modified: Thu, 17 Dec 2026 02:12:20 GMT  
		Size: 3.2 MB (3163579 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b26817ab635343798877458d5e46e0d0b3ed65474c8106ee150d9e0c9498270`  
		Last Modified: Thu, 17 Dec 2026 02:12:20 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:6c8f9497d4a3e4adff37c17da741ab3df2cd257679e606a4c3b1d56ff3d12767
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **242.9 MB (242850182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9f07f8429c7ad75ea2d251a358d27e8ec0b6ec2c346fc32a1046d2a35111b6f`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:11:27 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-11-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:11:27 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:11:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Thu, 17 Dec 2026 02:11:27 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:27 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:27 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:27 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:27 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:27 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:27 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:28 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:28 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:28 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:28 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:28 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9ffd9e0b2b466cc235c39740cd44f7dc4c267cadbb8477e722385f9edb3de9e`  
		Last Modified: Thu, 17 Dec 2026 02:12:17 GMT  
		Size: 203.2 MB (203249655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de64bc1ccc8dcf93f1afc21742fc706ac6570b48ec50fceae5545f14fa8954e3`  
		Last Modified: Thu, 17 Dec 2026 02:12:13 GMT  
		Size: 9.4 MB (9401465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b6551f676992935e529f958bfa4a93e98e2826d2e841abf3501ad48a40372d6`  
		Last Modified: Thu, 17 Dec 2026 02:12:13 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ef1b8b595176672811c076a7b9faf8449e2b4ee5825eaaaf23a23236016d574`  
		Last Modified: Thu, 17 Dec 2026 02:12:13 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:30896a12e9cd5a5d969259d401cece73ac70a1d94dbc2b8aa37c5f3973f74d90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3181596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ce64e26266786d9d1acff1d30beb61c76856babf87b3dbc733173b088e3480c`

```dockerfile
```

-	Layers:
	-	`sha256:3572af0ac6f226d80edabccbfedd9d44de310c76bba6ee54706958821548bdb7`  
		Last Modified: Thu, 17 Dec 2026 02:12:13 GMT  
		Size: 3.2 MB (3163899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b5f172c11184d2b8de8c4a9cf98dacd4471ee66518e64891435e54a885da9a5`  
		Last Modified: Thu, 17 Dec 2026 02:12:13 GMT  
		Size: 17.7 KB (17697 bytes)  
		MIME: application/vnd.in-toto+json
