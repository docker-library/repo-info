## `gradle:8-jdk11-corretto-al2023`

```console
$ docker pull gradle@sha256:87c6813f4a8f3be5d33163affacc823e3aff9f19f7ca672569493ed8ee6c954d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk11-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:32787f22f47e3724bab7d597dd5a0ac213993cd15dce01bd61602d540078200b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.3 MB (441337575 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6d2c6d2a057408718487bba11bed8d05d180d37c6641f4202c5c38633ed67e6`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:58 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:20:58 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:20:58 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:20:58 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Sun, 27 Dec 2026 00:11:19 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:11:19 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:11:19 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:11:20 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:11:20 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:11:20 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:11:20 GMT
ENV GRADLE_VERSION=8.14.9
# Sun, 27 Dec 2026 00:11:20 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sun, 27 Dec 2026 00:11:22 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:11:22 GMT
USER gradle
# Sun, 27 Dec 2026 00:11:23 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:11:23 GMT
USER root
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5fbf7f369ab714a6253824326b92798bff48d1987777e0fa07747e4dcb4cb24`  
		Last Modified: Sat, 26 Dec 2026 23:21:40 GMT  
		Size: 153.5 MB (153540423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6b1a070ef7ea266c926584cf9c84c0f6b4b1a066b33d535d6345d7c27dcdafd`  
		Last Modified: Sun, 27 Dec 2026 00:12:19 GMT  
		Size: 96.2 MB (96179678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b1041246e19cbd601a20c81567d508282d48059326f19e08c2e52238caf8725`  
		Last Modified: Sun, 27 Dec 2026 00:12:15 GMT  
		Size: 1.6 KB (1649 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a91203ea5bd30246ea5054aabcfa6c677ba24bb46022c501bfc188b92f1780f`  
		Last Modified: Sun, 27 Dec 2026 00:12:20 GMT  
		Size: 136.9 MB (136912729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd4b231d9f42bb0cee17aea85c3f00567c9618a6e171632f2513d0a9910b2e8`  
		Last Modified: Sun, 27 Dec 2026 00:12:15 GMT  
		Size: 54.9 KB (54911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:0ddd8fd003d65f8c20ebf38d44a61f3336950ff137913f6a5116778a812f1896
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12946372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa556dccca1ff65c9c2cdf854b934322308f08fb5dbfd4c9dc9d565506822821`

```dockerfile
```

-	Layers:
	-	`sha256:1f3f79d83beef8eb44658247db0821fdbcee3bfe51201a9a970c57a227d84c6d`  
		Last Modified: Sun, 27 Dec 2026 00:12:16 GMT  
		Size: 12.9 MB (12924707 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95fde12ca51441d5d8b25213e3e38e268aeaf1447a1d83145c87cfe76b83e18d`  
		Last Modified: Sun, 27 Dec 2026 00:12:15 GMT  
		Size: 21.7 KB (21665 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk11-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:120049b2c11ef7fcca5a267aa26afbc7c86c8c6b6a2d4fc82381c5339caaacd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **438.2 MB (438175588 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:957db4b143960149429c11c66942ea7992b11191bcb16100fa757420ae094cc9`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:42 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:27:42 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:27:42 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:27:42 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Sun, 27 Dec 2026 00:10:56 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:10:56 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:10:56 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:10:56 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:10:56 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:10:56 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:10:56 GMT
ENV GRADLE_VERSION=8.14.9
# Sun, 27 Dec 2026 00:10:56 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sun, 27 Dec 2026 00:10:59 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:10:59 GMT
USER gradle
# Sun, 27 Dec 2026 00:11:00 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:11:00 GMT
USER root
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55608c3a3f1fc761a72d3eabdd5ad6c969b3a3dbeca5a41bd6f64562656e84d2`  
		Last Modified: Sat, 26 Dec 2026 23:28:29 GMT  
		Size: 152.1 MB (152133011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74899201ca2678bb9bd5470c1134c0b49df3d02df9c9507abefcad15d9a3ee11`  
		Last Modified: Sun, 27 Dec 2026 00:11:58 GMT  
		Size: 95.6 MB (95557053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dd524b4029e90c6b03fc4dc0f9634f9e9300ad400b2b9e2573a9715361bd9de`  
		Last Modified: Sun, 27 Dec 2026 00:11:54 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf75cdc139446e57f296d1493d7309a935f969d01b790f410f3b25a67ce22fa2`  
		Last Modified: Sun, 27 Dec 2026 00:11:59 GMT  
		Size: 136.9 MB (136912693 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55ee98e214ab7009458167ff0cfd08cc191beb63a83553bfca8b85692c126bb7`  
		Last Modified: Sun, 27 Dec 2026 00:11:55 GMT  
		Size: 59.5 KB (59527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:6352af32551e3afbaa369348e401634446cd50bc172e5aefce6d2d16240b0176
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12946412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e60f8611a358826e5d5ece14b4ab7186d78b7d19e66f6ca335fa77a312ca4b5a`

```dockerfile
```

-	Layers:
	-	`sha256:c47574c7329f3454d1296665762f0f253e2142ae14875c11f8a27c33fccd9c93`  
		Last Modified: Sun, 27 Dec 2026 00:11:55 GMT  
		Size: 12.9 MB (12924550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:80b216c57b3dcbf966a8f66285b6b407b47841d45fb05fba8a8bb7b0789ee611`  
		Last Modified: Sun, 27 Dec 2026 00:11:54 GMT  
		Size: 21.9 KB (21862 bytes)  
		MIME: application/vnd.in-toto+json
