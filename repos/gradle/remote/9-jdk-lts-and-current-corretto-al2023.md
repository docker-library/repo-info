## `gradle:9-jdk-lts-and-current-corretto-al2023`

```console
$ docker pull gradle@sha256:1b7447ba88ee79217986102986ab1a76df4adfbf76d75b7fa55b8816b0a80df4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk-lts-and-current-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:98b1304d4c37dbe598da6acf25452ff369f175c35c356678cfce7b39b4facd09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **653.3 MB (653268594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e7b3ee0cb0d29208ebba6172f6b8b8697a4edbf6e4584e36f965403650e654`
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
# Thu, 10 Dec 2026 19:25:09 GMT
COPY /usr/lib/jvm/java-27-amazon-corretto /usr/lib/jvm/java-27-amazon-corretto # buildkit
# Thu, 10 Dec 2026 19:25:40 GMT
ENV JAVA_LTS_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 10 Dec 2026 19:25:40 GMT
ENV JAVA_CURRENT_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 10 Dec 2026 19:25:40 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:25:40 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:25:40 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:25:40 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle         && echo "Ensuring Gradle detects installed JDKs"     && echo "org.gradle.java.installations.auto-detect=false" > /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.auto-download=false" >> /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.fromEnv=JAVA_LTS_HOME,JAVA_CURRENT_HOME" >> /home/gradle/.gradle/gradle.properties # buildkit
# Thu, 10 Dec 2026 19:25:40 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:25:40 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:25:40 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:25:40 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:25:43 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:25:43 GMT
USER gradle
# Thu, 10 Dec 2026 19:25:44 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:25:44 GMT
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
	-	`sha256:5384bf694b4fef2a0227312bb06ac50f189e6a5460165b01b759ea15bd1de02b`  
		Last Modified: Thu, 10 Dec 2026 19:26:25 GMT  
		Size: 177.8 MB (177820807 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6801997d9d5462f4ae5e3f6bf91f746cd9884a29468399c7730a96b73f8ca857`  
		Last Modified: Thu, 10 Dec 2026 19:26:23 GMT  
		Size: 96.2 MB (96178012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e1f21bbffaaa925afd6d60fd5e0402507585acd34ef0610416ecee91627a0ab`  
		Last Modified: Thu, 10 Dec 2026 19:26:18 GMT  
		Size: 1.8 KB (1753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1add335a916fbc1b2c72542800afdee50167358b960f9c2949edf6a9179365b3`  
		Last Modified: Thu, 10 Dec 2026 19:26:24 GMT  
		Size: 135.0 MB (134971317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7ec86105f06e14585e07c83dd215653a3d63d77999ff0c3b27da07c8da7e89`  
		Last Modified: Thu, 10 Dec 2026 19:26:19 GMT  
		Size: 25.6 KB (25614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk-lts-and-current-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:262fd48db4cafe59b48684f210f4a1cde56e6a0c5c1229c3885564f0f4324a78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12923927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7571826e4ea913f15103ddee8e5fdb41b0613698a667cc1f2e040c041427848`

```dockerfile
```

-	Layers:
	-	`sha256:513ccb49b9f7e8a322f922551c12778bac206f2bcb55d506fa77c6a08fe5a0ce`  
		Last Modified: Thu, 10 Dec 2026 19:26:18 GMT  
		Size: 12.9 MB (12894417 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9447a0f61273061219c6263c8cf70aa31fc4bb234cd618219d994ad1459c1801`  
		Last Modified: Thu, 10 Dec 2026 19:26:18 GMT  
		Size: 29.5 KB (29510 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk-lts-and-current-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:4dd8f01bc54e6263bad7306ddfa276a14d6c0b2ca5b86683e2805226b9965fb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **647.6 MB (647606357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c8220424ef9b3b9a603ba3ea3aff4ac776f362da466edfe9850cdf707e98928`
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
# Thu, 10 Dec 2026 20:15:06 GMT
COPY /usr/lib/jvm/java-27-amazon-corretto /usr/lib/jvm/java-27-amazon-corretto # buildkit
# Thu, 10 Dec 2026 20:15:44 GMT
ENV JAVA_LTS_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 10 Dec 2026 20:15:44 GMT
ENV JAVA_CURRENT_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 10 Dec 2026 20:15:44 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:15:44 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:15:44 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:15:44 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle         && echo "Ensuring Gradle detects installed JDKs"     && echo "org.gradle.java.installations.auto-detect=false" > /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.auto-download=false" >> /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.fromEnv=JAVA_LTS_HOME,JAVA_CURRENT_HOME" >> /home/gradle/.gradle/gradle.properties # buildkit
# Thu, 10 Dec 2026 20:15:44 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:15:44 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:15:44 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 20:15:44 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 20:15:47 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:15:47 GMT
USER gradle
# Thu, 10 Dec 2026 20:15:47 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:15:47 GMT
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
	-	`sha256:d4877cb6979e3eb9642b76cf3f1b63e95c3471db9c7550e06d90319770f42a1e`  
		Last Modified: Thu, 10 Dec 2026 20:16:29 GMT  
		Size: 176.0 MB (176023911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a81ab21d9e8a1cc6e5ed7eb931c3dcff05ed8d134427b06ca09c27a8da35e0df`  
		Last Modified: Thu, 10 Dec 2026 20:16:27 GMT  
		Size: 95.6 MB (95558456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b82ebbd33835488af18e659417cdae2bdc441b6a75efbe11874979424ab8d08e`  
		Last Modified: Thu, 10 Dec 2026 20:16:21 GMT  
		Size: 1.8 KB (1756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a766b8f800fb0083285413c0b1c647b212fc577e16ba8f405420ab009074c9b4`  
		Last Modified: Thu, 10 Dec 2026 20:16:28 GMT  
		Size: 135.0 MB (134971295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27c41063c4a5b9e83d6c3711734c342926dc390a09b43290051940bfe1113275`  
		Last Modified: Thu, 10 Dec 2026 20:16:23 GMT  
		Size: 29.3 KB (29327 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk-lts-and-current-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:3fbb9c7fbbc8da64dfcb9fd5253bc541010281366082f69eb1246ec0f0669f15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12922464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a843986391443c8e8fd78849e08f3f76514c78215748040a04a99f24950d7ff8`

```dockerfile
```

-	Layers:
	-	`sha256:d7bdb7a2f8a1def8d4d993e45a71c666b04c36d4c3cdcda742c6e4e4419a00ba`  
		Last Modified: Thu, 10 Dec 2026 20:16:22 GMT  
		Size: 12.9 MB (12892635 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:38830aae79822cb16710f69ea3fc1582db87610460782ec21c37808ee2c4dd20`  
		Last Modified: Thu, 10 Dec 2026 20:16:21 GMT  
		Size: 29.8 KB (29829 bytes)  
		MIME: application/vnd.in-toto+json
