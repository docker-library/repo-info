## `gradle:9-jdk27-corretto-al2023`

```console
$ docker pull gradle@sha256:1891420d13ab4a243324ff9dfcc6b5850da0b34cf21e1f6e14c04f1394fed8c4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk27-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:9d52312bd457a284803c8d39bcef4a01b332375dada425cfc1842f101b68bd84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **477.5 MB (477475612 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38efd3e59e1d87dc4e630b4ed9bbf2b02755750d232e2da522482aef9e040d5d`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:12:03 GMT
ARG version=27.0.1.1.4-1
# Mon, 23 Nov 2026 21:12:03 GMT
ARG resource_version=27.0.1.1.4
# Mon, 23 Nov 2026 21:12:03 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:12:03 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:12:03 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:12:03 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Mon, 30 Nov 2026 21:43:32 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:43:32 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:43:32 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:43:32 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:43:32 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:43:32 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:43:32 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:43:32 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:43:34 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:43:34 GMT
USER gradle
# Mon, 30 Nov 2026 21:43:35 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:43:35 GMT
USER root
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1717f9b0b98bfb08e823ec71fb79b4dd96d1dd07eb65bfa718200690b9464de4`  
		Last Modified: Mon, 23 Nov 2026 21:12:25 GMT  
		Size: 192.0 MB (192023230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e60a85d1c2f4bb8f477f1144af2bdfacf4d4d91f1a0cb66f825ee364cf38100`  
		Last Modified: Mon, 30 Nov 2026 21:44:07 GMT  
		Size: 96.0 MB (95989282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70160d81ac65c8e81b2da054ecbce4a1529d7c6c049884ab7928289a3e87e1ad`  
		Last Modified: Mon, 30 Nov 2026 21:44:03 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:269290427fe52d0e287dfba3e6c792c871c249b01bbdc244351db9fb5e68e820`  
		Last Modified: Mon, 30 Nov 2026 21:44:08 GMT  
		Size: 134.9 MB (134870637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2087044f42fb90aa528f721641e4f03070636c73f7472595ebbfb7476f013c`  
		Last Modified: Mon, 30 Nov 2026 21:44:03 GMT  
		Size: 25.6 KB (25617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:31dea3608ebb0e97360e9730a92d0a8c4c34227f347fb4fb0df03d6158d9c113
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12696426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16cf3faec287c0e3582271d1645a4d2402103a276071475916f5e560841712b1`

```dockerfile
```

-	Layers:
	-	`sha256:567de094630bd428b1a104890b5aac39ac31eb1a5dd8509e40098cebdf6d3735`  
		Last Modified: Mon, 30 Nov 2026 21:44:03 GMT  
		Size: 12.7 MB (12674775 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b60050588756e419200cf746a28f19611f6829b9195e17b0c8360061c0a349f5`  
		Last Modified: Mon, 30 Nov 2026 21:44:03 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:ded0e979f0503e868d08c9f9f083326da91a09f26e2a6c14c33bd8c38bff6d06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **473.9 MB (473933298 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52bde17c62b0e3f409eca9879a2454620a8fc153aa619f7d8f19e5967d309501`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:12:30 GMT
ARG version=27.0.1.1.4-1
# Mon, 23 Nov 2026 21:12:30 GMT
ARG resource_version=27.0.1.1.4
# Mon, 23 Nov 2026 21:12:30 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:12:30 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:12:30 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:12:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Mon, 30 Nov 2026 21:33:11 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:33:11 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:33:11 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:33:11 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:33:11 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:33:11 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:33:11 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:33:11 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:33:14 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:33:14 GMT
USER gradle
# Mon, 30 Nov 2026 21:33:15 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:33:15 GMT
USER root
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0687269a2b943f4e29bf7eb92bb698ec1b3f4f1e862908a4347a89236116e81a`  
		Last Modified: Mon, 23 Nov 2026 21:12:55 GMT  
		Size: 190.2 MB (190189838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:803bfff27b555416923e72b1ff8404340629c36a5bcae86133928d7a5a0ad2b5`  
		Last Modified: Mon, 30 Nov 2026 21:33:50 GMT  
		Size: 95.4 MB (95392214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:712d5a13f5b5a95faeab6f98f94c2f2e110d9de7d7d3ba89f37f81c34ae494c4`  
		Last Modified: Mon, 30 Nov 2026 21:33:45 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c552d030ee46dfa019efa48441348edbe8bcdca4b42d08afa3e93f8edf68a420`  
		Last Modified: Mon, 30 Nov 2026 21:33:50 GMT  
		Size: 134.9 MB (134870636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a2f68db8f07214f376511e078e19b8b0ab5226bce38633b3448a8e4d4fec2c7`  
		Last Modified: Mon, 30 Nov 2026 21:33:45 GMT  
		Size: 29.3 KB (29347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:b8e31792e0bc5cb47307b66fa9b914ab49a87fd542c13725ae9aee5cdac06e8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12695625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e062f387237d22f19a63d7a754222dabcf8cd420f2778bff6089a92cd6b88e09`

```dockerfile
```

-	Layers:
	-	`sha256:25ca3d76ebe3123bfafaa2d2dfcf8aa1b7f8be8ae9330683f718ffe6c42c1c7f`  
		Last Modified: Mon, 30 Nov 2026 21:33:46 GMT  
		Size: 12.7 MB (12673779 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68f66d1a89709e8f221003b2302783840a57d6996158fb6833f9eb78159a1bec`  
		Last Modified: Mon, 30 Nov 2026 21:33:45 GMT  
		Size: 21.8 KB (21846 bytes)  
		MIME: application/vnd.in-toto+json
