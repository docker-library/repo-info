## `gradle:8-jdk11-corretto-al2023`

```console
$ docker pull gradle@sha256:cad64329b9db87fb969ae6e6b1b87fda5545566a53d3b9e1808a85d437a6a1a6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk11-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:0868622818f3ee21647e61abdf3534688ee3852d8bb37a0c329210d412edb1b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.3 MB (441304000 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2977b7ccf6e00cbd2ad7e14095f9cac603ca56c58b844a7baad4cc4ca99b275f`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:19:20 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:19:20 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:19:20 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:19:20 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:19:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Wed, 16 Dec 2026 04:36:59 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:36:59 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:36:59 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:36:59 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:36:59 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:36:59 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:36:59 GMT
ENV GRADLE_VERSION=8.14.9
# Wed, 16 Dec 2026 04:36:59 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Wed, 16 Dec 2026 04:37:02 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:37:02 GMT
USER gradle
# Wed, 16 Dec 2026 04:37:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:37:03 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25f1a0f1127440feea8ecc1b634bb1147e004574211130a05b90345cf08bf382`  
		Last Modified: Wed, 16 Dec 2026 03:20:06 GMT  
		Size: 153.5 MB (153539517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d5cc427f105073f3415d53e99acc284adb0f194aff08791372ae93add9c0ddf`  
		Last Modified: Wed, 16 Dec 2026 04:38:02 GMT  
		Size: 96.2 MB (96171309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b07bf35791732093d0792cf9725a0d51c5964e49dc9b4ea8febe8dcdc0821e0a`  
		Last Modified: Wed, 16 Dec 2026 04:37:58 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:778d5303b2e9eb95ce818f45da6e34fad2a09553978131412adeeb5a0c062567`  
		Last Modified: Wed, 16 Dec 2026 04:38:03 GMT  
		Size: 136.9 MB (136912693 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c364726dbb7d200c4d4e833fc5318e6bb0a02e389e15eb48d55555e5ed7b66`  
		Last Modified: Wed, 16 Dec 2026 04:37:58 GMT  
		Size: 54.9 KB (54911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:1883fc1405150813d7c77a387eb309881d1098f7b326c5229063ffd80000f6ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12946370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5191d50c5bafe949471599f3d41fc4fdff4e059fa049cccadaad2110ead8f26`

```dockerfile
```

-	Layers:
	-	`sha256:994d11b5709d9223daf38d9b3f52a5c557a49f06e7e4933f57410095035de458`  
		Last Modified: Wed, 16 Dec 2026 04:37:59 GMT  
		Size: 12.9 MB (12924705 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1de8d326d16e55a8d367d779f97be5185c48ab25857995076b7560c7d655019`  
		Last Modified: Wed, 16 Dec 2026 04:37:58 GMT  
		Size: 21.7 KB (21665 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk11-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:832ef71376810e670b1679b0b07d264e4bfdb26867190d96435d189108520fef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **438.2 MB (438150897 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d941e1f70b515d8e2de99ff01eb52679670428975e054c90ddf1d6e0b8fcee29`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:12 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:50:12 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:50:12 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:50:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Wed, 16 Dec 2026 04:56:24 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:56:24 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:56:24 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:56:24 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:56:24 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:56:24 GMT
ENV GRADLE_VERSION=8.14.9
# Wed, 16 Dec 2026 04:56:24 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Wed, 16 Dec 2026 04:56:28 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:56:28 GMT
USER gradle
# Wed, 16 Dec 2026 04:56:28 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:56:28 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b044a4ccb3d5451d3334acaa30d7902319a95fd82c64285e8cf7908f37d8da`  
		Last Modified: Wed, 16 Dec 2026 03:51:13 GMT  
		Size: 152.1 MB (152133963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c63b1cddc1c76e2ca1ac71555ba72fbbf95c81844ffe09ff02bf80eedd74eacc`  
		Last Modified: Wed, 16 Dec 2026 04:57:31 GMT  
		Size: 95.6 MB (95555205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25010cfc0c8b14d59eaf9cf411d4eb316da9ef28f56249d04ad54c2230fe3e59`  
		Last Modified: Wed, 16 Dec 2026 04:57:27 GMT  
		Size: 1.6 KB (1644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b00b3d7a1fcaea424dee60fb465af2dd35e77c4d173ede7363312ac2881201c1`  
		Last Modified: Wed, 16 Dec 2026 04:57:32 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:647cab8123ae6450919b463f126420bd4b1bf7e6fcc73531a68564ee1f481982`  
		Last Modified: Wed, 16 Dec 2026 04:57:27 GMT  
		Size: 59.5 KB (59529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:695b8a8ccd9d5de09e0eb1b33800589f1d08032142784cda3ab0ef025034b20e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12946410 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52ccb8d741c457c995247852b13e5b86e13b110ccec8d64772fe531fb6472f1f`

```dockerfile
```

-	Layers:
	-	`sha256:3e9731b5b8a5b916ba2411d57222e1c826d16915702fe7bdee3cbe2980395701`  
		Last Modified: Wed, 16 Dec 2026 04:57:28 GMT  
		Size: 12.9 MB (12924548 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00cdf5fcaa003d95239a5e30dcec51d99bfb85800937136225b3d459dbb767fb`  
		Last Modified: Wed, 16 Dec 2026 04:57:27 GMT  
		Size: 21.9 KB (21862 bytes)  
		MIME: application/vnd.in-toto+json
