## `gradle:9-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:3bf858aae054e99c9cebe15410763b36a889544da57695a59dfb8ab055131e0a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:abfe502cec7121f554b2273eff5fab56e33940cd04aaf4e51ba0884d9ec90ab6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **443.2 MB (443225506 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00089113dd3f6d5ed952c0f5fdcb39fc1e98dfecf4909a5c04aaa45322693e5e`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:07 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:07 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:07 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:07 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:07 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 10 Dec 2026 19:24:11 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:24:11 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:24:11 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:24:11 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:24:11 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:24:11 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:24:11 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:24:11 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:24:14 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:24:14 GMT
USER gradle
# Thu, 10 Dec 2026 19:24:15 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:24:15 GMT
USER root
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f88f13b57c70d1adf503ecb78896d5b1fbb1b555d69c7212c2251e6dd09f690`  
		Last Modified: Wed, 09 Dec 2026 22:11:28 GMT  
		Size: 157.4 MB (157428842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6f02f961c629d34176d1b1bb0abd098aa2377a36187e278a916c5a985ed5aa7`  
		Last Modified: Thu, 10 Dec 2026 19:24:50 GMT  
		Size: 96.2 MB (96174506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a33b74cf6f02d359dfeea642ab5a86ba3c231ae56080226a696a4b39834ae60e`  
		Last Modified: Thu, 10 Dec 2026 19:24:45 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d96745738cca2e5c696f9a11cddff84f2f91b3b4bece289f07cb09f57f7da23a`  
		Last Modified: Thu, 10 Dec 2026 19:24:50 GMT  
		Size: 135.0 MB (134971315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07b261ca6f339013ffa4fdd36e8cddfea8e2395b767df8081293dd7f2a5f86e6`  
		Last Modified: Thu, 10 Dec 2026 19:24:45 GMT  
		Size: 25.6 KB (25622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:97333052ec1ed55592e762ebc747c5e32c927e2aaea9a6796ca06bc45017e4ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12722146 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63a8744e8ed54aa0a9075f4a1cc8c059c0e300fbb83d12de244e205d913dd397`

```dockerfile
```

-	Layers:
	-	`sha256:740888115f63fdc8e75df9b77b08fa25a28aab7d69091cc13a9b1e813de7baa2`  
		Last Modified: Thu, 10 Dec 2026 19:24:46 GMT  
		Size: 12.7 MB (12700649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:496a44c10892561f54fb604c54001e0644a5b283198ec55c9fb4ebe709b373e8`  
		Last Modified: Thu, 10 Dec 2026 19:24:45 GMT  
		Size: 21.5 KB (21497 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:159dcd59693613e7275ec4e1b3c690de30384013d1b292c8c8d569784118b26d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **440.3 MB (440339220 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d2a6b0c0bd18a3cdaccb59f6e9fc9cc86f1772ba190fe0b7455cdbc9ffee602`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:48 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:48 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:10:48 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:10:48 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:48 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 10 Dec 2026 20:14:04 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:14:04 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:14:04 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:14:04 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:14:04 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:14:04 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:14:04 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 20:14:04 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 20:14:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:14:07 GMT
USER gradle
# Thu, 10 Dec 2026 20:14:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:14:07 GMT
USER root
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da674e4f1c06f823453d968bb3d1246c3c398d50d674f38dcae2ffa766584c90`  
		Last Modified: Wed, 09 Dec 2026 22:11:11 GMT  
		Size: 156.3 MB (156292418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abfa0116b4f6d83808770669f5d5ad800ea558c88703123b6cdb5e84aa92e3f`  
		Last Modified: Thu, 10 Dec 2026 20:14:41 GMT  
		Size: 95.6 MB (95558193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbc4a6e8795606329921bba4a612b65f22f766281f877c2a2cf668f9059d4d80`  
		Last Modified: Thu, 10 Dec 2026 20:14:36 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:688256a7afce4483464e9e283a56316eea089f6b03aca8a86138ff3b52412014`  
		Last Modified: Thu, 10 Dec 2026 20:14:42 GMT  
		Size: 135.0 MB (134971312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fa1cb46def8b6757ca582aa936b4845b409d18b56a2c24bf7275ef191275161`  
		Last Modified: Thu, 10 Dec 2026 20:14:37 GMT  
		Size: 29.3 KB (29331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:7ad2db0a0f3eedc5438f94a463c75e3610d6ad5e95eb189196b6fb7a12d1926c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12721342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d3da5a43c13fef1fa1ac20fd2b182f504020bbd64bd270195cac78aec345054`

```dockerfile
```

-	Layers:
	-	`sha256:1c13bd59c95c997cf08c7f328f99f7a9b5621c9c52729a5b34fdcfcece5bf025`  
		Last Modified: Thu, 10 Dec 2026 20:14:37 GMT  
		Size: 12.7 MB (12699649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2995e51e6790d03f3ad0ba0ae40b5136ac41ce8a0bb719323e0c35827ba30cae`  
		Last Modified: Thu, 10 Dec 2026 20:14:36 GMT  
		Size: 21.7 KB (21693 bytes)  
		MIME: application/vnd.in-toto+json
