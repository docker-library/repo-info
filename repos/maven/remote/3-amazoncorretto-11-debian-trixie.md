## `maven:3-amazoncorretto-11-debian-trixie`

```console
$ docker pull maven@sha256:f347d218fbd5d774e8ea95b121e70fc8ad88dfb94e6034e109cc44fecae75c70
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:682136f3b65e3047ad3071661b604348e7c879fc4dfa5a61faceb8fe6aded7e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **242.2 MB (242178372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c067afc2dec07f9b5b3744209ce4f61bcd7d726efbfebf653e6369019f6436f2`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:20:14 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-11-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:20:14 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:20:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Sat, 19 Dec 2026 03:20:14 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:20:14 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:20:14 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:20:14 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:20:14 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:20:14 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:20:14 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:20:14 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:20:14 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:20:14 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:20:14 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:20:14 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47faf441210e0732b9689deb0d43ecc526bcf9155d5e7b2c8e3ad0c78ad31c1c`  
		Last Modified: Sat, 19 Dec 2026 03:21:16 GMT  
		Size: 202.8 MB (202846041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3c8145d707accad760c95048e070c3d39b7b1551922519ff418d2a15c33d394`  
		Last Modified: Sat, 19 Dec 2026 03:21:12 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf9a73205bc565acf3e63c8917cfa19bc5ff3ebc4aac69652dfcc168f3a0b37d`  
		Last Modified: Sat, 19 Dec 2026 03:21:12 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61b9b39101bc43b2434a6e4dc7799db107e37cb7cc48f4f9ea7b0c206faafbb8`  
		Last Modified: Sat, 19 Dec 2026 03:21:12 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:638ca48b1d895001fb85d8a42937c0d84eee78293b6635d7b20f07f2ded3ee4f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3181216 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5ef695f803429b51aebae8710288eb62497c595866c09b1c85e5c4c9d386d4a`

```dockerfile
```

-	Layers:
	-	`sha256:4cab80629d76c63d66a98315df6ff1144991566fdf1792aa7c26e3f9464cce62`  
		Last Modified: Sat, 19 Dec 2026 03:21:12 GMT  
		Size: 3.2 MB (3163687 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad54624c7307718afeff04a9508f13e56ab35cce4e1ad91cd03a0c849127bb2d`  
		Last Modified: Sat, 19 Dec 2026 03:21:12 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:a0fdb2f50b05f60ef11870d168283e817cfa20b1e8d3fdab8d11e21c2e637dc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **239.6 MB (239605166 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f22c41df39b32dc1fc89c36063ffb67492d836e0a2663a53c20296649c0321d0`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:29:43 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-11-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:29:43 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:29:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Sat, 19 Dec 2026 03:29:43 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:29:43 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:29:43 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:29:43 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:29:43 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:29:43 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:29:43 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:29:43 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:29:43 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:29:43 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:29:43 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:29:43 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab6e39514daa8170cb0486462c4c14afcfcc96542495497affa426d845d21a08`  
		Last Modified: Sat, 19 Dec 2026 03:30:40 GMT  
		Size: 199.9 MB (199918348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:940af8d04cfd0d5feb614e1a97dee5168a526fae7ba4777cfe11d68eadd74e84`  
		Last Modified: Sat, 19 Dec 2026 03:30:37 GMT  
		Size: 9.4 MB (9401497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f65e16e4da2aeb70059affad18ef92801b7a9a9155d56ded395ca907ed310ad`  
		Last Modified: Sat, 19 Dec 2026 03:30:36 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac7f23073edb978771d2df77a846ddaf8edd13f546cfe3ec85a40e40f3584a41`  
		Last Modified: Sat, 19 Dec 2026 03:30:36 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:268e3ee11022f46f07c68b169c8cd681471f48b51d36bddefec7e71f2d80bcd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3181705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c03c10f74cb71f0600f68ee274392e4675b4c31bfc46379c4a7885a312ec634`

```dockerfile
```

-	Layers:
	-	`sha256:1d3e6b246c688962f0741b088bb5c112dd55560e81d9162ee50e807643117ec4`  
		Last Modified: Sat, 19 Dec 2026 03:30:36 GMT  
		Size: 3.2 MB (3164007 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a107f3860c33de323fd879dfa643ed4a59ba92ff1fd10b9e84fe11114eeb4dd1`  
		Last Modified: Sat, 19 Dec 2026 03:30:36 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
