## `maven:3-amazoncorretto-21-alpine`

```console
$ docker pull maven@sha256:29114ef6fea96595c877f946c9bcd8e05f766edca17a216fe37cca2a522380ff
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-alpine` - linux; amd64

```console
$ docker pull maven@sha256:9f4d86efd22ada1d1ba02138a9d98fcbb0a22afd7ed2cbd0ca3bdb641ce86664
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.9 MB (177927251 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adb3d1fdf6ce40fc16620fbcaf8a0c0557b2081e1fb96bb0780b08e3bb9d857c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:34:28 GMT
ARG version=21.0.13.1.2
# Tue, 17 Nov 2026 21:34:28 GMT
# ARGS: version=21.0.13.1.2
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-21=$version-r0 &&     rm -rf /usr/lib/jvm/java-21-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:34:28 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:34:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:34:28 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 02 Dec 2026 08:37:21 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 02 Dec 2026 08:37:21 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:37:21 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:21 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:21 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:37:21 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:37:21 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:37:21 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:37:21 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:37:21 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:37:21 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:37:21 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:37:21 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b10506b98573fc52f312327af66070fe317acddc57241cf0c7ed418a2d8b1c6d`  
		Last Modified: Tue, 17 Nov 2026 21:34:46 GMT  
		Size: 162.5 MB (162504606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b251332ee067a82cbd0b46467aaac633b79e6fdb44c55b1662627f23bc46e36`  
		Last Modified: Wed, 02 Dec 2026 08:37:29 GMT  
		Size: 2.2 MB (2216691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13714576aa1da75ae92bbdd76a129ad98fc9d56c078a66042c02b20120266073`  
		Last Modified: Wed, 02 Dec 2026 08:37:29 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dde45050cc3db66550dc3df14e19627ebc8a7ee085f1622b58869b3df1b8190`  
		Last Modified: Wed, 02 Dec 2026 08:37:29 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:254d3cd49609b883947a3cdf41e0aad7f2dfdd670e1496d26f0f2bbc12e147f5`  
		Last Modified: Wed, 02 Dec 2026 08:37:29 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:305606946794c05a37b8eff94cc06dac753d0af2d42928bbd74e864710913088
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **741.6 KB (741602 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e439e8f3cfa530867017df39773caedad7408338df9ca19ec62512bb37aafb66`

```dockerfile
```

-	Layers:
	-	`sha256:e62b3ab76b67e6fc2b1a43d9538ac0500b30fa77fe06f0fab96ec1367e7fc762`  
		Last Modified: Wed, 02 Dec 2026 08:37:29 GMT  
		Size: 727.1 KB (727075 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5989f0fc200e0ac1c22ec96cfa7cc3d5145df3949c59eeb9a8eba06bd0b39127`  
		Last Modified: Wed, 02 Dec 2026 08:37:29 GMT  
		Size: 14.5 KB (14527 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:e32d2e64ca9ce21f44e87560416d0a06d4dc5dfadb7afad866fdbdac52aaa9e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.3 MB (176305830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:869776e8b9f24740ae4540568d904f65b431ee2629c1e50df7df7cd7599878b2`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:34:26 GMT
ARG version=21.0.13.1.2
# Tue, 17 Nov 2026 21:34:26 GMT
# ARGS: version=21.0.13.1.2
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-21=$version-r0 &&     rm -rf /usr/lib/jvm/java-21-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:34:26 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:34:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:34:26 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 02 Dec 2026 08:42:47 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 02 Dec 2026 08:42:47 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:42:47 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:47 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:47 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:42:47 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:42:47 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:42:47 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:42:47 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:42:47 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:42:47 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:42:47 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:42:47 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80c97a46e32e1c4e68ad47f0561940c920a9112057806fc50e25c72f904c3dce`  
		Last Modified: Tue, 17 Nov 2026 21:34:45 GMT  
		Size: 160.5 MB (160506789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67f454e34202a347b55074bffa58c2d31cc4d70a1e86801e067536711bf089ac`  
		Last Modified: Wed, 02 Dec 2026 08:42:55 GMT  
		Size: 2.3 MB (2256157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:460ab0b0ecaf0b4946eb90cf0b3a28f3ec50338d14c39b1dd9d254ddb30db8ba`  
		Last Modified: Wed, 02 Dec 2026 08:42:55 GMT  
		Size: 9.4 MB (9351283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8937186e6821a215cc57a8d7157f88f22dcf1c830874edd62c4edacf0ffd744`  
		Last Modified: Wed, 02 Dec 2026 08:42:55 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d92d73597cc1d9b035754a6f3ef09318be12d5692be84c79dff401d1f199fda`  
		Last Modified: Wed, 02 Dec 2026 08:42:55 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:dd74d50aad2cbe363e5d89d234bee4e7deef75c7b7a3238cbba6f9ec2e8e5d74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **740.5 KB (740493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35772b919ae004977a5a572943486f01bcb94089e7967031954da321a98f9587`

```dockerfile
```

-	Layers:
	-	`sha256:10e8a013bd95a3e33e382c2328dfa0e8e5b15d14d90447a2b8bb96a3aea917df`  
		Last Modified: Wed, 02 Dec 2026 08:42:55 GMT  
		Size: 725.8 KB (725832 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f986e72deef8f0945e31ab8599535cf4387841e2d831b6c2e80daa511ad979c`  
		Last Modified: Wed, 02 Dec 2026 08:42:55 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
