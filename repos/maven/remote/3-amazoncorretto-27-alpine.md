## `maven:3-amazoncorretto-27-alpine`

```console
$ docker pull maven@sha256:1547702a34bf973a847d8daf068a8bf188861d1cfaa349beb33dc913725291de
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-alpine` - linux; amd64

```console
$ docker pull maven@sha256:286a67169b483108ae39b7b277cf391639ceef4bd65e44f477229e586ada1df2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **198.9 MB (198875178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45825e9bd6b6889db833fb36c97f3c515bfbf04d279bf8f8d1d371bbb0efa46c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:35:32 GMT
ARG version=27.0.1.1.4
# Tue, 17 Nov 2026 21:35:32 GMT
# ARGS: version=27.0.1.1.4
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-27=$version-r0 &&     rm -rf /usr/lib/jvm/java-27-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:35:32 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:35:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:35:32 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 16 Dec 2026 06:15:55 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 16 Dec 2026 06:15:55 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:15:55 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:55 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:55 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:15:55 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:15:55 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:15:55 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:15:55 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:15:55 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:15:55 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:15:55 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:15:55 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c196f8248b1bcf45ed9f94ac04ead94b6524fe7ed222a3b0b7e0a57cfa2345f6`  
		Last Modified: Tue, 17 Nov 2026 21:35:52 GMT  
		Size: 183.5 MB (183452194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a072c02b977212a41b355d24e14cbb5f287b709e5daff1b06bed64c5168b8d58`  
		Last Modified: Wed, 16 Dec 2026 06:16:29 GMT  
		Size: 2.2 MB (2217026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f00a43bac8032d99cffc0adc68e17b4533dc58e775d2c910e93089b3d1fd60ea`  
		Last Modified: Wed, 16 Dec 2026 06:16:29 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0e7dcac58619a448fbbc8e2ed64ca5c6b711d51d9f45c4f1fc0c3e6d7f7f1e2`  
		Last Modified: Wed, 16 Dec 2026 06:16:29 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b157e4ca63ca73a5d270a0a0c3074db9c848c1ed0c8ff83eb8d08fa039a9cf0`  
		Last Modified: Wed, 16 Dec 2026 06:16:28 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:03e719721d51433b1ea75764768c7804ef1edb9f7d1351b31f6d2a281bc0afa3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **787.0 KB (786994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b60458da0210a44161fedfc5e9db5ab220daac4b9023839e911a63e6f1a9961`

```dockerfile
```

-	Layers:
	-	`sha256:46f080bffc07b2d42a544682dfa95843e1b1d990355f3d24683197a6fbc35794`  
		Last Modified: Wed, 16 Dec 2026 06:16:29 GMT  
		Size: 772.5 KB (772466 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:056917f34751107b7636d97b91e444f32d66a6c496e542b67ff175c0dc2483e2`  
		Last Modified: Wed, 16 Dec 2026 06:16:29 GMT  
		Size: 14.5 KB (14528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:c8975a8e0cd1334d3921a381fecfcf554385aa96caf386b7e658e124ab15b328
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.9 MB (196889491 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e521fc8351786aead9d060aad7a1eda8f364798ca381a4d8b8004c19e61258ca`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:35:35 GMT
ARG version=27.0.1.1.4
# Tue, 17 Nov 2026 21:35:35 GMT
# ARGS: version=27.0.1.1.4
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-27=$version-r0 &&     rm -rf /usr/lib/jvm/java-27-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:35:35 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:35:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:35:35 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 16 Dec 2026 06:16:23 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 16 Dec 2026 06:16:23 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:16:23 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:23 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:23 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:16:23 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:16:23 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:16:23 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:16:23 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:16:23 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:16:23 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:16:23 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:16:23 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b01843f82117616cde1f2d288182cb74f549946c6c545c8e460bd73f901351cc`  
		Last Modified: Tue, 17 Nov 2026 21:35:57 GMT  
		Size: 181.1 MB (181090334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8aa18a755e981bc55b207729a9f31f347e2d301894c1a5989aae961927eee96`  
		Last Modified: Wed, 16 Dec 2026 06:16:56 GMT  
		Size: 2.3 MB (2256278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8bedaf3a155fcebac88aa25070fdcf87ec8d5a197f1d4100ea7b20e6b7c9c47`  
		Last Modified: Wed, 16 Dec 2026 06:16:56 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ed1535052ee6a11b8a98d4d4d5bfdf302a3ee583371efccfbebaff589891f37`  
		Last Modified: Wed, 16 Dec 2026 06:16:56 GMT  
		Size: 853.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b097cf2ec566df27eb63dda0c0e3702daf43e537aa56f65e50c3159c326806ae`  
		Last Modified: Wed, 16 Dec 2026 06:16:56 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:7905d8a71772e764554de41a8655835be366046bebe7f749e221ac391e5e0171
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **785.9 KB (785923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70e59a824b73add30733bef405480de5dc59d0904e589dce393391ba650b9f6c`

```dockerfile
```

-	Layers:
	-	`sha256:9792f17f14384df72da60b2da41ef88e5563f4bcedfcf7c56385ca0ec3a1553e`  
		Last Modified: Wed, 16 Dec 2026 06:16:56 GMT  
		Size: 771.3 KB (771262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23e9c1848bcc8ea515ed1300b1af7059951d800c35f3b5a1915e432f7b6b67c6`  
		Last Modified: Wed, 16 Dec 2026 06:16:55 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
