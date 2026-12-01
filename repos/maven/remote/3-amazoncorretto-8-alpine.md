## `maven:3-amazoncorretto-8-alpine`

```console
$ docker pull maven@sha256:393fdbadbab5b7ba59214bae9b82114547351e962567d9103c981e4a59db3647
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-alpine` - linux; amd64

```console
$ docker pull maven@sha256:8bde9b63f8e894aecbdb0862ef998b741829b3fd0834fe273ddf31927ec75d2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.3 MB (116283511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb3b6097a8dad32f5e04a44424860d3af0a89d0a930e259716c4c63b27ff0251`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 18 Nov 2026 02:45:56 GMT
ARG version=8.514.01.1
# Wed, 18 Nov 2026 02:45:56 GMT
# ARGS: version=8.514.01.1
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-8=$version-r0 &&     rm -rf /usr/lib/jvm/java-8-amazon-corretto/lib/src.zip # buildkit
# Wed, 18 Nov 2026 02:45:56 GMT
ENV LANG=C.UTF-8
# Wed, 18 Nov 2026 02:45:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Wed, 18 Nov 2026 02:45:56 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Mon, 30 Nov 2026 22:38:36 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Mon, 30 Nov 2026 22:38:36 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:38:36 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:36 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:36 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:38:36 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:38:36 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:38:36 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:38:36 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:38:36 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:38:36 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:38:36 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:38:36 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e3f050ef40c7b21f48d5ed39a54ecaccebb123b035cd70b56ce187377a3618e`  
		Last Modified: Wed, 18 Nov 2026 02:46:10 GMT  
		Size: 100.9 MB (100871929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5249b7067b939d5e26c7197968d78eb3b33a9954ec06c121de695c5153978bdf`  
		Last Modified: Mon, 30 Nov 2026 22:38:44 GMT  
		Size: 2.2 MB (2205634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8deffeca41b84f5c2fd637160fe7d82e127e41b86ca277b132a06c7cd7516fb8`  
		Last Modified: Mon, 30 Nov 2026 22:38:44 GMT  
		Size: 9.4 MB (9351269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10bee70b04d63470e7a09b6b51aecb5f00d3e18ae917b2883ad2c0ba1f6a7ba9`  
		Last Modified: Mon, 30 Nov 2026 22:38:44 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e05e95742ec6fbc4e0934ee6bed37f4cf59e7d92a1fca2348efae3e27d00c2c0`  
		Last Modified: Mon, 30 Nov 2026 22:38:44 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:3c4442a49bdf63609ec9d6244eff171ab40cf8f556cef4ad0b1cbc6a76bae400
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **405.6 KB (405577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32444111e0c67a847814109b83a2565c1d0d907347445362d7b70fdaec707d0b`

```dockerfile
```

-	Layers:
	-	`sha256:0a725d8f0747fbad6f33d7af08f4ef4d59fe976c793b2931336a55506b5a3f12`  
		Last Modified: Mon, 30 Nov 2026 22:38:44 GMT  
		Size: 391.1 KB (391062 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1fd189cdeedfac6fa5bcf294091333217e2d8ca2a1050f559e09ed484ddafc7`  
		Last Modified: Mon, 30 Nov 2026 22:38:44 GMT  
		Size: 14.5 KB (14515 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:63533ab087c1153fd67041ed178d763fc6b20ef327643f192412273a7069b3ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116487410 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69688f0af6f8d56ed59fba56ca4f995c7782590561abf8dd41a6c0b56e1bd4f4`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 18 Nov 2026 02:46:06 GMT
ARG version=8.514.01.1
# Wed, 18 Nov 2026 02:46:06 GMT
# ARGS: version=8.514.01.1
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-8=$version-r0 &&     rm -rf /usr/lib/jvm/java-8-amazon-corretto/lib/src.zip # buildkit
# Wed, 18 Nov 2026 02:46:06 GMT
ENV LANG=C.UTF-8
# Wed, 18 Nov 2026 02:46:06 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Wed, 18 Nov 2026 02:46:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Mon, 30 Nov 2026 21:40:14 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Mon, 30 Nov 2026 21:40:14 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:40:14 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:14 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:14 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:40:14 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:40:14 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:40:14 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:40:14 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:40:14 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:40:14 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:40:14 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:40:14 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e576624f05eb0f2521d62afbbdc2eb858a5cb3be712a470ca788f21e74350b0`  
		Last Modified: Wed, 18 Nov 2026 02:46:21 GMT  
		Size: 100.7 MB (100699676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:161f56e1af589d5760406f419b84e67a2f073af1e5a70cff786ec32d2cd71768`  
		Last Modified: Mon, 30 Nov 2026 21:40:21 GMT  
		Size: 2.2 MB (2244847 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5856ff112b983f2c9d07b44f521811ba33c60ad32d53e8efb2b86df06e59dd4e`  
		Last Modified: Mon, 30 Nov 2026 21:40:22 GMT  
		Size: 9.4 MB (9351286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:755c3c366334a649a836a19234316c97834c45933bc4fbe4e67324ddef8c528f`  
		Last Modified: Mon, 30 Nov 2026 21:40:21 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32300afe2a466d3d32de45be78853e7d003d776c72334fd6c4fa41fdf8766ef5`  
		Last Modified: Mon, 30 Nov 2026 21:40:21 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:7f3babf7cd5ae4ea351f91fb3abb4931b9877e9d72ce1af16880d5fa761a35be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **405.2 KB (405179 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23ac9f81d40ade1dce28a9f1f2a7f80335426fb5dd858afb50b9eec01a45eac7`

```dockerfile
```

-	Layers:
	-	`sha256:2308a17019f10a75eb576721d8d4cf343743525d20d9e569938d7f6e28cb5bf9`  
		Last Modified: Mon, 30 Nov 2026 21:40:21 GMT  
		Size: 390.5 KB (390532 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:158d6422e09c1741d2fb6c83a8710ff2b37098a13b2c0cd3b25c37d4e4f4b380`  
		Last Modified: Mon, 30 Nov 2026 21:40:21 GMT  
		Size: 14.6 KB (14647 bytes)  
		MIME: application/vnd.in-toto+json
