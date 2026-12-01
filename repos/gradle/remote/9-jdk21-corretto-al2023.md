## `gradle:9-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:1511c8a6072dff239ee637e9d7aa853b031cfe3e6548464c962a1afcf290e532
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:bc3288b095f13101b008c063a64d1717d71f61638a17aba83a2bd06a6c0e776f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **456.2 MB (456187883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cd89b61f24e540ca016df5d6f49b926382c9aa192d1182614dcf3d066ba309d`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:11:10 GMT
ARG version=21.0.13.1.2-1
# Mon, 23 Nov 2026 21:11:10 GMT
ARG resource_version=21.0.13.1.2
# Mon, 23 Nov 2026 21:11:10 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:11:10 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:11:10 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:11:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Mon, 30 Nov 2026 21:41:25 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:41:25 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:41:25 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:41:25 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:41:25 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:41:25 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:41:25 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:41:25 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:41:29 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:41:29 GMT
USER gradle
# Mon, 30 Nov 2026 21:41:29 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:41:29 GMT
USER root
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8e73054eee66204c4cdf6fd0bc50066ac938949202dc045d51a5fb24558d98e`  
		Last Modified: Mon, 23 Nov 2026 21:11:31 GMT  
		Size: 170.7 MB (170740292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c13e51eb223aca8bd3590faeba80552bafa9704a5848bfdd30007f17dd87044d`  
		Last Modified: Mon, 30 Nov 2026 21:42:02 GMT  
		Size: 96.0 MB (95984496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29bf46c80b613621d10a60a5d20ac3376e2ce3530e0437bc8fd6067f8ae5b4f1`  
		Last Modified: Mon, 30 Nov 2026 21:41:58 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c77a2f5d95dc991c83334d4522297540cd8d5828204ddec6fbe7f4e1d6b407b`  
		Last Modified: Mon, 30 Nov 2026 21:42:03 GMT  
		Size: 134.9 MB (134870638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9c667922899ff2465b04b21fd1205c7650ca597c01dcdfdd9e4a6becf9de39d`  
		Last Modified: Mon, 30 Nov 2026 21:41:58 GMT  
		Size: 25.6 KB (25610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:ea5e8d88871997a7a29b370fe537acedc022e63aa450959a973523540a6d1366
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12693080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:261c3de0d9f91f690336d7dd47d453b63cbd48551638dd147849ca0db9c2cf1b`

```dockerfile
```

-	Layers:
	-	`sha256:c72838a182add4d668df451ad0364473eac3c331d52d9467d373f1342e89f142`  
		Last Modified: Mon, 30 Nov 2026 21:41:58 GMT  
		Size: 12.7 MB (12671429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f00dc57c724914ef4949af57d227a9a0b087c9ee554dd131aab25a1d7044298`  
		Last Modified: Mon, 30 Nov 2026 21:41:58 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:c5a674657e92e78a17fd1d41666b153bdfb460357ae849290a3fc87d081cd8b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **452.8 MB (452774151 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c01b69b4c959e1cde074b3c4b200bcaa542e93dd933f67543013ad1ffdf69223`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:11:33 GMT
ARG version=21.0.13.1.2-1
# Mon, 23 Nov 2026 21:11:33 GMT
ARG resource_version=21.0.13.1.2
# Mon, 23 Nov 2026 21:11:33 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:11:33 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:11:33 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:11:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Mon, 30 Nov 2026 21:31:10 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:31:10 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:31:10 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:31:10 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:31:10 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:31:10 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:31:10 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:31:10 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:31:13 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:31:13 GMT
USER gradle
# Mon, 30 Nov 2026 21:31:13 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:31:13 GMT
USER root
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3c5906de93097486d58f51f3713562f2ab1fdaaf15d9ffc6925f4d84d7760b6`  
		Last Modified: Mon, 23 Nov 2026 21:11:57 GMT  
		Size: 169.0 MB (169031685 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c64cb05e442e73b1b92ba13114630127ad2a1964c00741195e68756c9b80379a`  
		Last Modified: Mon, 30 Nov 2026 21:31:48 GMT  
		Size: 95.4 MB (95391233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c7d195695c72a18114c2a3909adc3a8682b4921cada60558a60eb8c8ccfd80`  
		Last Modified: Mon, 30 Nov 2026 21:31:44 GMT  
		Size: 1.6 KB (1643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d7c714d41c33ef9de6c44e25be2440a7bf5a9829bf9d8c7ad1c4c156706cfa6`  
		Last Modified: Mon, 30 Nov 2026 21:31:49 GMT  
		Size: 134.9 MB (134870640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da6fe198fc1dacfa8d5c79349d48788031d98c1523e0a02d417aff80be095602`  
		Last Modified: Mon, 30 Nov 2026 21:31:44 GMT  
		Size: 29.3 KB (29334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:3bc67f85aa76db6a23b6121472ba44cc5c3589949212631c82b997e504544264
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12692280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:675fb5a785467de288844fcaa38067a5c208f02fbf46520ae87460ebcd164c34`

```dockerfile
```

-	Layers:
	-	`sha256:b822af2abdf3b7d404b1e7d051229663c0259a86034d0b58a01c48fa0e49c476`  
		Last Modified: Mon, 30 Nov 2026 21:31:45 GMT  
		Size: 12.7 MB (12670432 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ad658c33e5d1ed48072607502677559ebf8c5b72042834d0317c5208a3f8b91`  
		Last Modified: Mon, 30 Nov 2026 21:31:44 GMT  
		Size: 21.8 KB (21848 bytes)  
		MIME: application/vnd.in-toto+json
