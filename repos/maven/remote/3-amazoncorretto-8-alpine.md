## `maven:3-amazoncorretto-8-alpine`

```console
$ docker pull maven@sha256:85059a2a4fc8e640a7dfef257d50e5a8658cc2662873841a1e78d68567cc407e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-alpine` - linux; amd64

```console
$ docker pull maven@sha256:fbd06368f23c33c67c527fa88bfea89386ceaa880915acc92b938520ce85f593
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.3 MB (116333741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:627584b7329f3d41835d9c2eac982bab1bcbd58ed77577f288489df38abdeb77`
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
# Thu, 17 Dec 2026 02:14:04 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Thu, 17 Dec 2026 02:14:04 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:14:04 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:04 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:04 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:14:04 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:14:04 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:14:05 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:14:05 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:14:05 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:14:05 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:14:05 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:14:05 GMT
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
	-	`sha256:d2e92bfdac21d15ff7b0429edd565641647b03205a683955a49998758abc3d6e`  
		Last Modified: Thu, 17 Dec 2026 02:14:37 GMT  
		Size: 2.2 MB (2205632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8957563a8896c420da204405dbb59509c7f30d341c162505770d41ef7a8ff440`  
		Last Modified: Thu, 17 Dec 2026 02:14:37 GMT  
		Size: 9.4 MB (9401472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:963a93e314ec6dec87aed2618e52c9f7a5aab86e95be4cf83b3f4e3b9ca7c22f`  
		Last Modified: Thu, 17 Dec 2026 02:14:37 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:366a413d472752adcd9024272bd5704d08424111f4f17de4ceb01f94f57183b6`  
		Last Modified: Thu, 17 Dec 2026 02:14:37 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:d7da43536f83f8013a4a21f899a786968a795feccff0e54879a89de55149715d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **464.0 KB (464049 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37bd8db4ffb3368c3df9e94b0c80d0c515c20bd90486741e7004dc6da4ae6c94`

```dockerfile
```

-	Layers:
	-	`sha256:0fecf952ee8b716c86c992f6202e9164bd475cddeed9c0aac42b433fb3d680ec`  
		Last Modified: Thu, 17 Dec 2026 02:14:37 GMT  
		Size: 449.5 KB (449534 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fdf5edf528e986701e0c24d9aa902040a106757cd2ea747ce18a36d4c1f96aa7`  
		Last Modified: Thu, 17 Dec 2026 02:14:37 GMT  
		Size: 14.5 KB (14515 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:571cfea7c3b5134eae60ac7184c296924f5f5bca575724b29fc7481b562bfeb4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116537641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ab4d15d9dc86d36c39ce475bebe8c1358557a5fdc00e910025b46a46f882f70`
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
# Thu, 17 Dec 2026 02:13:58 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Thu, 17 Dec 2026 02:13:59 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:13:59 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:59 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:59 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:13:59 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:13:59 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:13:59 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:13:59 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:13:59 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:13:59 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:13:59 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:13:59 GMT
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
	-	`sha256:3b62e0850d0e225be7782a6bbd2ff760915bc4af013aa39f60fd9728aa2ad98e`  
		Last Modified: Thu, 17 Dec 2026 02:14:38 GMT  
		Size: 2.2 MB (2244863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d5da0ceacb68b39aa0382c5f35a4eeacc07ea1cf6760b495693588d14fef196`  
		Last Modified: Thu, 17 Dec 2026 02:14:38 GMT  
		Size: 9.4 MB (9401473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5ba578b2b954eda90ece8b51d87238dcd8aca41e5e68f6ea624f86380c00d33`  
		Last Modified: Thu, 17 Dec 2026 02:14:38 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fa573906450bdb7a74a49dee8b512bf90216b0d5b68bfe2845c24c8b8db0240`  
		Last Modified: Thu, 17 Dec 2026 02:14:38 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:c8943bdc75a564492450b7cb109600d9cbc6c7c528c7e4cd8f09890014baad04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **463.7 KB (463685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:997702b4945396645d12eece3402a58d4f33a84ccad058db28f0d955c84d65b1`

```dockerfile
```

-	Layers:
	-	`sha256:438624cefebb11d461ec4703d684a31b47eedc417addf3e397cf0393a3903511`  
		Last Modified: Thu, 17 Dec 2026 02:14:38 GMT  
		Size: 449.0 KB (449037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:59767252b72a7d55d80ad0d628b27992aa4a1194965a2fdf5306294f3ec63acf`  
		Last Modified: Thu, 17 Dec 2026 02:14:37 GMT  
		Size: 14.6 KB (14648 bytes)  
		MIME: application/vnd.in-toto+json
