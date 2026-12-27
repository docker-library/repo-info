## `gradle:8-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:1e3c9c9d2b6f381c2f64651473f9c0af49e1ca5ec447ce501ad455d5129e654c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:9030c789990e5628527a6b1ccc32d899352476bf906e834ee172fb5915c78c7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.5 MB (458542028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c419796185287436c8e1b423d1d516f5ae9322a213d3cbd604e9fd1bbae4cfac`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:20 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:23:20 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:23:20 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:20 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:20 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sun, 27 Dec 2026 00:11:05 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:11:05 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:11:05 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:11:05 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:11:05 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:11:05 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:11:05 GMT
ENV GRADLE_VERSION=8.14.9
# Sun, 27 Dec 2026 00:11:05 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sun, 27 Dec 2026 00:11:08 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:11:08 GMT
USER gradle
# Sun, 27 Dec 2026 00:11:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:11:09 GMT
USER root
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48616990467cc6d698889d6ec77ac718b0fb63aeca2c579903a353f58abac2bf`  
		Last Modified: Sat, 26 Dec 2026 23:24:07 GMT  
		Size: 170.7 MB (170741689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926cbd9472b0771dcdc782b880a7b857d848e8982a7e8be576934aedae09c905`  
		Last Modified: Sun, 27 Dec 2026 00:12:01 GMT  
		Size: 96.2 MB (96182868 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c11ada9ae544802e35e1f35d2e97ce4729679af9eb611a0dd887e93eddec5908`  
		Last Modified: Sun, 27 Dec 2026 00:11:57 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f462965f748dde2ea73a381199210a3cdeda702563cf1b908698236ad91b1df3`  
		Last Modified: Sun, 27 Dec 2026 00:12:02 GMT  
		Size: 136.9 MB (136912729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69fb7289b10d2a873eb4b3a7e85fd63511854d8c9226b10c6d92c66ededf6398`  
		Last Modified: Sun, 27 Dec 2026 00:11:57 GMT  
		Size: 54.9 KB (54910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:23a30299314c78a0e71b0c04df2e6335d3b40bb0112e8ae0c9196f07d89940d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12922835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ba31a2ea8bdf6d0cbfc05e536a92e1340f12a24a87a44c4110fdcf10115bf4`

```dockerfile
```

-	Layers:
	-	`sha256:818e49c8e923e524619c6478f9a77ffd238b566b4a08460fc77bf0cf035ec6c9`  
		Last Modified: Sun, 27 Dec 2026 00:11:58 GMT  
		Size: 12.9 MB (12901812 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78d073856e537d1fb88529c3f47f9ea91ef61c1fafca92491745c6433d8daa2f`  
		Last Modified: Sun, 27 Dec 2026 00:11:57 GMT  
		Size: 21.0 KB (21023 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:e07d7ce560679a517b5ae24572999b2f0d730b796cd3b5197efe2f770b84c697
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **455.1 MB (455078988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f4a3f7c3013d4477b26933a3e662ac9686d2c2aafc62e2432b8198659399735`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:05 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:30:05 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:30:05 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:05 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:05 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sun, 27 Dec 2026 00:10:48 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:10:48 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:10:48 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:10:48 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:10:48 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:10:48 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:10:48 GMT
ENV GRADLE_VERSION=8.14.9
# Sun, 27 Dec 2026 00:10:48 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sun, 27 Dec 2026 00:10:51 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:10:51 GMT
USER gradle
# Sun, 27 Dec 2026 00:10:51 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:10:51 GMT
USER root
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a842576ac122ee0f25b30bb7b1415fcb6786ecd42fb96a3946cfd2ac76f5e426`  
		Last Modified: Sat, 26 Dec 2026 23:31:07 GMT  
		Size: 169.0 MB (169032562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac36bced546f847be854c4bf10037e030b666454fa5dd143eab5f123ea996e47`  
		Last Modified: Sun, 27 Dec 2026 00:11:50 GMT  
		Size: 95.6 MB (95560861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e543395c1ce74876cf83d22826dd28d9e9c1dd5659ce6036b6e50ae864ba6e4`  
		Last Modified: Sun, 27 Dec 2026 00:11:45 GMT  
		Size: 1.6 KB (1648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:747d71db0c6a9237dfbf753489ef47e2f3d78a31d9685a04e4a1427f84e76cbd`  
		Last Modified: Sun, 27 Dec 2026 00:11:51 GMT  
		Size: 136.9 MB (136912733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb018052615b417379f8230dae424671e1fc78790cf89f23f4fc8d8dbaf076c7`  
		Last Modified: Sun, 27 Dec 2026 00:11:45 GMT  
		Size: 59.5 KB (59526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:8486d1191169150f0c584b43d6d3df123fe7dbe4320f3a9c6fea6f6adf62162c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12921987 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14a501a6c3ac6ef214799854a0b8b033e4a8f24b9d2fe243e00837f8f5a56105`

```dockerfile
```

-	Layers:
	-	`sha256:782ad79ed3b573b7b80732bddf6434d74a17fdf4be04c0dff4224a26da3f3764`  
		Last Modified: Sun, 27 Dec 2026 00:11:46 GMT  
		Size: 12.9 MB (12900791 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a481c1d849a8b57ac80ee224175ba6458c7939d8d23b64439dc7234bdffc36c`  
		Last Modified: Sun, 27 Dec 2026 00:11:45 GMT  
		Size: 21.2 KB (21196 bytes)  
		MIME: application/vnd.in-toto+json
