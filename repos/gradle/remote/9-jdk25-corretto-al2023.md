## `gradle:9-jdk25-corretto-al2023`

```console
$ docker pull gradle@sha256:09ddc2c5f007c219feab334c7ac6f390db0643734c16f33119ed824b7d53f2b3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk25-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:a02a2097866e9d441902dd012b4d45a9577fb2b19638ee7c701c8311634ca80d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **475.4 MB (475446227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d870a0703a24fee82c2712af5bdd17875b1e279a44239ccdb294328ed153724`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:09 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:09 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:09 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:09 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:09 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 10 Dec 2026 19:18:57 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:18:57 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:18:57 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:18:57 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:18:57 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:18:57 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:18:57 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:18:57 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:18:59 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:18:59 GMT
USER gradle
# Thu, 10 Dec 2026 19:19:00 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:19:00 GMT
USER root
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21b2b688f6541ce9b19e57c72ee7c83431b9c9a550d9d2638d74b53458fd1e08`  
		Last Modified: Wed, 09 Dec 2026 22:12:32 GMT  
		Size: 189.6 MB (189647515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ee85d323b62e70deecfdd593376849622d78ba3c7eb59c12a1e1d350e3a1c87`  
		Last Modified: Thu, 10 Dec 2026 19:19:33 GMT  
		Size: 96.2 MB (96176558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91b3c906b385258f8936e06b988210a71f04537dba1ed5681ad69b21331db6f4`  
		Last Modified: Thu, 10 Dec 2026 19:19:30 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a2e6c5230c5e93ae97ff07cd30210c704b6a4103f769ef3d590edd17e152fea`  
		Last Modified: Thu, 10 Dec 2026 19:19:34 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cafb7c5b13dd886a248d24016188046ee6a4e89b3f521e5cc5ea0f692b4f92d`  
		Last Modified: Thu, 10 Dec 2026 19:19:30 GMT  
		Size: 25.6 KB (25617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:a8352bdbfb08f83f27ad88f673a929ab378f73f7cfdc347880b3d1fbc3b436b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12737523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:acb415c7c6efd13dc6385930145bfe2508caf2606c2f240019b8bdfe549792bd`

```dockerfile
```

-	Layers:
	-	`sha256:5243251ea7d1173f0b083fa0f2b5e04ff8e3a61e5c8048890558951dd76518ff`  
		Last Modified: Thu, 10 Dec 2026 19:19:30 GMT  
		Size: 12.7 MB (12715254 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9babb50379a9318d9a3fb87a66d9f378437f1c7dba84180aefe06413e32a7a34`  
		Last Modified: Thu, 10 Dec 2026 19:19:30 GMT  
		Size: 22.3 KB (22269 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:2c049648b3ecb55efe6091a8b5b88a4c8a8e21c27858e5d9f04bb752e4e6c9f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **471.6 MB (471583273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f22574ec107abcb73d0449b364a3db375e7a98154855d03a73b30747bfa51008`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:07 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:07 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:07 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:07 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:07 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 10 Dec 2026 20:10:38 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:10:38 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:10:38 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:10:38 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:10:38 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:10:38 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:10:38 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 20:10:38 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 20:10:42 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:10:42 GMT
USER gradle
# Thu, 10 Dec 2026 20:10:42 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:10:42 GMT
USER root
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc25359efadc20a68b8ec462a9f34915c2c11994f09030b4367e95229d84c930`  
		Last Modified: Wed, 09 Dec 2026 22:12:33 GMT  
		Size: 187.5 MB (187535293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba4e210dbde1244270e4644358f7ef8cd88da7739d378549ea11a00349df36c2`  
		Last Modified: Thu, 10 Dec 2026 20:11:18 GMT  
		Size: 95.6 MB (95559365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faf3bc37942b31c39926ce2fe321fd59cbfca2829237cb67f56df1e0cd034c8e`  
		Last Modified: Thu, 10 Dec 2026 20:11:13 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc7fe6aa278a414a0c81f279bfecefbc6447187a1612fb23238a03225ff62701`  
		Last Modified: Thu, 10 Dec 2026 20:11:19 GMT  
		Size: 135.0 MB (134971313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a7274786a36defed22b587582af251d7f5c2a1a65dd97e451ac4f8a5caf7604`  
		Last Modified: Thu, 10 Dec 2026 20:11:13 GMT  
		Size: 29.3 KB (29337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:d51e20ab959ee471bf327ae193e90d0f9280d79376bb9b39b723a088ae0a430f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12736782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc0ebd0a47b13c47935861aa80ecf529b0ebc8f74ccb1a1772f8be456e8daf73`

```dockerfile
```

-	Layers:
	-	`sha256:c5d80b4512d9021d43a6e16fddaaa955e04e27c39febb0c891dc12fc583f6718`  
		Last Modified: Thu, 10 Dec 2026 20:11:14 GMT  
		Size: 12.7 MB (12714292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:46a5bd1cba3dac0f424e9876de6d4835dbd67c4f055470043e8cdd2a55c453e4`  
		Last Modified: Thu, 10 Dec 2026 20:11:13 GMT  
		Size: 22.5 KB (22490 bytes)  
		MIME: application/vnd.in-toto+json
