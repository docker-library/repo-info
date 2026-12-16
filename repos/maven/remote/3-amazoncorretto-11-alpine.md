## `maven:3-amazoncorretto-11-alpine`

```console
$ docker pull maven@sha256:f31f7d3d77e1f08eb8f73cd569e9c334c597531ae5137f9ec24b5d10db02670f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-alpine` - linux; amd64

```console
$ docker pull maven@sha256:b765eed12df8d9db2f0b9d15d07e01cba093d1b439970fca170e914082222b7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.5 MB (159474589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:328ff1b633e87ef4388451cf1d012b8c02f41e20caefb4fc888e6e313ee8e88f`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 18 Nov 2026 02:46:44 GMT
ARG version=11.0.33.1.1
# Wed, 18 Nov 2026 02:46:44 GMT
# ARGS: version=11.0.33.1.1
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-11=$version-r0 &&     rm -rf /usr/lib/jvm/java-11-amazon-corretto/lib/src.zip # buildkit
# Wed, 18 Nov 2026 02:46:44 GMT
ENV LANG=C.UTF-8
# Wed, 18 Nov 2026 02:46:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Wed, 18 Nov 2026 02:46:44 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 16 Dec 2026 06:14:03 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 16 Dec 2026 06:14:03 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:03 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:03 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:03 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:03 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:03 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:03 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:03 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:03 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:03 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:03 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:03 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6cdac157e08babd0b2ee2368f2c7af4b134cdab291b87107420553e2f2f365`  
		Last Modified: Wed, 18 Nov 2026 02:47:00 GMT  
		Size: 144.1 MB (144051743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5517ef5fe59528ba4cea908d151b14d1e42ed8855dd5ff67142bb2c4f1f96725`  
		Last Modified: Wed, 16 Dec 2026 06:14:34 GMT  
		Size: 2.2 MB (2216889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59c64cc28d42a56711b2edf117d844f9a6c5f6bea3719bf61094ade0027c1c57`  
		Last Modified: Wed, 16 Dec 2026 06:14:34 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e4fb4651398aa01fafb80223b370abab8bc69db71acd780929ad9ad6648db29`  
		Last Modified: Wed, 16 Dec 2026 06:14:33 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa2a09853cb23b981199b145ba86bd0e598d8fbf1d14a5264e354a3d58b21206`  
		Last Modified: Wed, 16 Dec 2026 06:14:33 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:c5c5a27b1f2fb473fa90bf4748627213bb5efa405e231cbd923cab254fcda31e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **797.6 KB (797577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0cfa89b839db6e6bf40b837250a34239c5155bf17265c7097064a10f0a7d41d`

```dockerfile
```

-	Layers:
	-	`sha256:41ac6747459af42468040453a317dd18ac22dca9ffd50b594d25dcd1f45dde1d`  
		Last Modified: Wed, 16 Dec 2026 06:14:33 GMT  
		Size: 783.0 KB (783049 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21c115a50bf512b00ee07f8dfdc075a9f95629d418323fc2a5469097f51938b4`  
		Last Modified: Wed, 16 Dec 2026 06:14:33 GMT  
		Size: 14.5 KB (14528 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:e665e2cceab7f6ffe80746dc4b43d56f6839ef63474c6c03be7bb2464999b9f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.2 MB (158209971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abc8e41b6fae32d3ea39cef7b43de53773b49e653e7268b1e81c93a1df408a4b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 18 Nov 2026 02:46:51 GMT
ARG version=11.0.33.1.1
# Wed, 18 Nov 2026 02:46:51 GMT
# ARGS: version=11.0.33.1.1
RUN wget -O /THIRD-PARTY-LICENSES-20200824.tar.gz https://corretto.aws/downloads/resources/licenses/alpine/THIRD-PARTY-LICENSES-20200824.tar.gz &&     echo "82f3e50e71b2aee21321b2b33de372feed5befad6ef2196ddec92311bc09becb  /THIRD-PARTY-LICENSES-20200824.tar.gz" | sha256sum -c - &&     tar x -ovzf THIRD-PARTY-LICENSES-20200824.tar.gz &&     rm -rf THIRD-PARTY-LICENSES-20200824.tar.gz &&     wget -O /etc/apk/keys/amazoncorretto.rsa.pub https://apk.corretto.aws/amazoncorretto.rsa.pub &&     SHA_SUM="6cfdf08be09f32ca298e2d5bd4a359ee2b275765c09b56d514624bf831eafb91" &&     echo "${SHA_SUM}  /etc/apk/keys/amazoncorretto.rsa.pub" | sha256sum -c - &&     echo "https://apk.corretto.aws" >> /etc/apk/repositories &&     apk add --no-cache amazon-corretto-11=$version-r0 &&     rm -rf /usr/lib/jvm/java-11-amazon-corretto/lib/src.zip # buildkit
# Wed, 18 Nov 2026 02:46:51 GMT
ENV LANG=C.UTF-8
# Wed, 18 Nov 2026 02:46:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/default-jvm
# Wed, 18 Nov 2026 02:46:51 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/default-jvm/bin
# Wed, 16 Dec 2026 06:14:07 GMT
RUN apk add --no-cache bash openssh-client # buildkit
# Wed, 16 Dec 2026 06:14:07 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:07 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:07 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:07 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:07 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:07 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:07 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:07 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:07 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:07 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:07 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:07 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33dffa0d8d7161e3966ea004f19975c11fb20e46cd9b3b3b25283e539a0c969d`  
		Last Modified: Wed, 18 Nov 2026 02:47:08 GMT  
		Size: 142.4 MB (142410797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9adcd32ae676a60242f3ba37d6b014a80537a4e5317fb13a6a00b578cf4717b4`  
		Last Modified: Wed, 16 Dec 2026 06:14:43 GMT  
		Size: 2.3 MB (2256297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:930a87a495460236f5b031984d3ac436d53ee061a1f9dc7ff12e8275535006e7`  
		Last Modified: Wed, 16 Dec 2026 06:14:43 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff66d7780b558ea126ac801880880e13b168c3d8e412e4072445fea59e1c5ee1`  
		Last Modified: Wed, 16 Dec 2026 06:14:43 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:538bad8a2b4451322cca93e39ac0a7c431e30f9e3f19bf0d5eccdc5bfa6846a8`  
		Last Modified: Wed, 16 Dec 2026 06:14:43 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:4b7bec69a7c60203cc8e12241dab9de274adc81704407f25798e31f891037ffc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **797.1 KB (797146 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9130503a1a4d59bf45310bb7f8108ade5bfbcbf4ba02fff2308cd531e6282b7f`

```dockerfile
```

-	Layers:
	-	`sha256:65c6815a538e07d01cc2af6ce04676e4d6815939aec0a513b2011b1eb7260469`  
		Last Modified: Wed, 16 Dec 2026 06:14:43 GMT  
		Size: 782.5 KB (782485 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fe3769fc83c26cd87fa81ec3da549471c5691f5590f91f2e62a87ab0d2da2b2d`  
		Last Modified: Wed, 16 Dec 2026 06:14:43 GMT  
		Size: 14.7 KB (14661 bytes)  
		MIME: application/vnd.in-toto+json
