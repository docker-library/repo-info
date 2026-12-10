## `gradle:8-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:cca5d482b3c43db12634b38d6c2618ef9cd28d998da0bc60297e2358d312d944
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:fd5c9fd0c9e58b855168bad87d4cccb222334aa9e1dbb79fbbf6c0ccd3f7f3a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **445.2 MB (445196054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afe55368d7e96f91add3146f09d867d9f54f55533eb4e9e5d4c01b1cf6270a80`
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
# Thu, 10 Dec 2026 19:26:58 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:26:58 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:26:58 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:26:59 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:26:59 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:26:59 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:26:59 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 10 Dec 2026 19:26:59 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 10 Dec 2026 19:27:02 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:27:02 GMT
USER gradle
# Thu, 10 Dec 2026 19:27:02 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:27:02 GMT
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
	-	`sha256:92a256ebcf7ae6b69b43b323059d09c0adfa6b474a79df2f1d5dfd342122aac7`  
		Last Modified: Thu, 10 Dec 2026 19:27:36 GMT  
		Size: 96.2 MB (96174366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79468128532ea6af73d2d5b422b83a0070d54142d6581d97c405230314778f67`  
		Last Modified: Thu, 10 Dec 2026 19:27:32 GMT  
		Size: 1.6 KB (1644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c46b7819d067d390dc0c7e2e280a81ad4ed9fd1fe2e742f0d13dd4bbe96faf8e`  
		Last Modified: Thu, 10 Dec 2026 19:27:36 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9cb98a03be58080bd8ae2d06623e6e98f913fb5644190f03f171b7eb3d626`  
		Last Modified: Thu, 10 Dec 2026 19:27:32 GMT  
		Size: 54.9 KB (54896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:8906465b304ef56a938d072f3afa4220c907a56b17d43298ee97e914a8fc1aeb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12685479 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ec116af2eca49f37aa6b338f0f96db76af736b00d4c4ded6c7e124403a35235`

```dockerfile
```

-	Layers:
	-	`sha256:53e11d639032ebe28b01ccf67535fe21a50baa32ac6b00ab686ca53c1b69c6a6`  
		Last Modified: Thu, 10 Dec 2026 19:27:33 GMT  
		Size: 12.7 MB (12664614 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bec637da3d62a656df75bdfdb81ab1b769d4526771473eef25fab1c20504dccf`  
		Last Modified: Thu, 10 Dec 2026 19:27:32 GMT  
		Size: 20.9 KB (20865 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:b73bb5474902320429bcc0a6bc4425f6ebaa9da2fcd4aca78bc9c1b3169abdbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **442.3 MB (442309810 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36ea3a0f95bd986d3bcc50a071b443fd7bce968feb4a148b51260ae623e64421`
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
# Thu, 10 Dec 2026 20:16:30 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:16:30 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:16:30 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:16:31 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:16:31 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:16:31 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:16:31 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 10 Dec 2026 20:16:31 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 10 Dec 2026 20:16:33 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:16:33 GMT
USER gradle
# Thu, 10 Dec 2026 20:16:34 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:16:34 GMT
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
	-	`sha256:e3aa0979d9b0fb076cdeecc78b504654bbd32c9279357e76e1cafe2f06d486f0`  
		Last Modified: Thu, 10 Dec 2026 20:17:10 GMT  
		Size: 95.6 MB (95557164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bb04bc1716ceceb98042ffd20fed04033594888c9bee799f94e9facaf6628a2`  
		Last Modified: Thu, 10 Dec 2026 20:17:04 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6087f11477ea1084b98cb5f737e543fb0a3e41ad840429678b9127b84de21b0d`  
		Last Modified: Thu, 10 Dec 2026 20:17:11 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e334b45948de41f3bf255b51d72771538372ea986a19c3935677710e727e2b3`  
		Last Modified: Thu, 10 Dec 2026 20:17:04 GMT  
		Size: 59.5 KB (59532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:dd2c7dc41b04859993ae598212a46c157503d9aec0612a422b9bd5ac0966e836
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12684628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d817119e912860089a59a5c2232ca8b8206f23c298a42195d426af313ef4d03`

```dockerfile
```

-	Layers:
	-	`sha256:dd822271e6e921f25c5a4e4a3b5c3b0aa8502949b43366e4b488c490936252f0`  
		Last Modified: Thu, 10 Dec 2026 20:17:05 GMT  
		Size: 12.7 MB (12663590 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2051af1ba2d1a8cfdf044aa353cd38c46d31944ab90f56ed8af8783773446201`  
		Last Modified: Thu, 10 Dec 2026 20:17:04 GMT  
		Size: 21.0 KB (21038 bytes)  
		MIME: application/vnd.in-toto+json
