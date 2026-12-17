## `maven:3-amazoncorretto-25-alpine`

```console
$ docker pull maven@sha256:ea64b3455e4979fc23461603aa076b616788e0882028e6e341380b03f1aef825
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-alpine` - linux; amd64

```console
$ docker pull maven@sha256:3d43b224b95690a460ac4e89008ac4593e80291709c9de5a4b1513e79c3f7263
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.0 MB (197019516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14a99096c17b7cb02ff84285c6c8dbed7090182b47eb6398b85a110f089ac9d3`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:34:56 GMT
ARG version=25.0.5.1.2
# Tue, 17 Nov 2026 21:34:56 GMT
# ARGS: version=25.0.5.1.2
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-25=$version-r0 &&     rm -rf /usr/lib/jvm/java-25-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:34:56 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:34:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:34:56 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Thu, 17 Dec 2026 02:12:52 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Thu, 17 Dec 2026 02:12:52 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:12:52 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:52 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:52 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:12:52 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:12:52 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:12:52 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:12:52 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:12:52 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:12:52 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:12:52 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:12:52 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4700543510a61f921876f15fb15d33a2e42174d5e3c8d6271af05d6ea1833073`  
		Last Modified: Tue, 17 Nov 2026 21:35:15 GMT  
		Size: 181.5 MB (181545560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71fb7f629f650cd860a0950b88810d20087b276cee1cdbe0c2b86e4a5d5e5f9a`  
		Last Modified: Thu, 17 Dec 2026 02:13:28 GMT  
		Size: 2.2 MB (2217767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fa030197043f26d3f148b63f398e49d8509cb07c6af533498833d344f287619`  
		Last Modified: Thu, 17 Dec 2026 02:13:28 GMT  
		Size: 9.4 MB (9401481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f96c05cadd66d3eadd246049f58b18056f7a9811abb190fd9e747414fee946d9`  
		Last Modified: Thu, 17 Dec 2026 02:13:28 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ae19d2af28f734dc31f9590b96322c47966647b6b11326277c67eb940d7b966`  
		Last Modified: Thu, 17 Dec 2026 02:13:28 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:5722ac951382123e3228131a5875659190772fa0b3918e4a36556e6fa654500a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **801.4 KB (801440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa4316164d024739277381eebf48f494953062e70bdfe28e5b6de3526d95a75e`

```dockerfile
```

-	Layers:
	-	`sha256:1327e92fbbb9ae9d05255e7cacc04e58b60da59b20012558fb2526a8c1e199d7`  
		Last Modified: Thu, 17 Dec 2026 02:13:28 GMT  
		Size: 786.9 KB (786914 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5bbe8803c6f1600cf5e4f9a5940a0da0e927b06e3fb68fd4ad7b931ab9d63be4`  
		Last Modified: Thu, 17 Dec 2026 02:13:28 GMT  
		Size: 14.5 KB (14526 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:ef5c5e92cb0fa75721f5840fcb4a5b5cd0f6e95906916ea46cfe2f9860ba73c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.0 MB (194953560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76f48e57ac54978e4a54a957a0d754080eaa6f1932dee7e0e8110c81dca5045b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 21:34:55 GMT
ARG version=25.0.5.1.2
# Tue, 17 Nov 2026 21:34:55 GMT
# ARGS: version=25.0.5.1.2
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-25=$version-r0 &&     rm -rf /usr/lib/jvm/java-25-amazon-corretto/lib/src.zip # buildkit
# Tue, 17 Nov 2026 21:34:55 GMT
ENV LANG=C.UTF-8
# Tue, 17 Nov 2026 21:34:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Tue, 17 Nov 2026 21:34:55 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Thu, 17 Dec 2026 02:12:39 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Thu, 17 Dec 2026 02:12:39 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:12:39 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:39 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:39 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:12:39 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:12:39 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:12:39 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:12:39 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:12:39 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:12:39 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:12:39 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:12:39 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee16bb05063a1144fb2c65be130f34675a6a95bd089db06bda0b10a16d1dd65c`  
		Last Modified: Tue, 17 Nov 2026 21:35:18 GMT  
		Size: 179.1 MB (179103832 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2382df8f74beaf601f63ada41ecb91bc68226d1c2ad164033aa163220ebed912`  
		Last Modified: Thu, 17 Dec 2026 02:13:13 GMT  
		Size: 2.3 MB (2256614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe4bd97e14850d71f2e0c2eff9f07b0889bf10506be701c62cefe976c5da4e58`  
		Last Modified: Thu, 17 Dec 2026 02:13:13 GMT  
		Size: 9.4 MB (9401484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f690d178edfd440aba90c52d0c01327745428c8b6c2e33a3200be05350a4d787`  
		Last Modified: Thu, 17 Dec 2026 02:13:13 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:381f0c9c0245fa14977f4255525d1c2f44f5758a8009cb551c898d5593e75ae3`  
		Last Modified: Thu, 17 Dec 2026 02:13:13 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:b91b80a946f9509e22a3aef97d90a7aad66ca3eb986301b462eb7689c3d72255
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **800.4 KB (800371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3433424f8f996465ecb01b39212f36130983fe714aaa0046a179a6752f0d2b08`

```dockerfile
```

-	Layers:
	-	`sha256:86dd8b6f5610758bc0a5512c4139504c909f010dc8669fa41d45ead638fd8dc3`  
		Last Modified: Thu, 17 Dec 2026 02:13:13 GMT  
		Size: 785.7 KB (785710 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d366103cd7dab201bf3f0b6b43cebda81da6779b1bca98b14100af4c78c79954`  
		Last Modified: Thu, 17 Dec 2026 02:13:12 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
