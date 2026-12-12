## `gradle:8-jdk11-corretto-al2023`

```console
$ docker pull gradle@sha256:1323a283db2d7de3d01f9934a4a3e63513f0d29c38fb47bbe32b3b760f44ff42
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk11-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:2760e5b72433faf93302c015d8f6f2174d0f35b3dd2116389f3d5452df1dd696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.3 MB (441304370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02b48f7379199e1e756bc898c11178413732e88192144f6d2c022ff3b9caf40d`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:04 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:04 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:04 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:04 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Sat, 12 Dec 2026 00:19:17 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:19:17 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:19:17 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:19:17 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:19:17 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:19:17 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:19:17 GMT
ENV GRADLE_VERSION=8.14.9
# Sat, 12 Dec 2026 00:19:17 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sat, 12 Dec 2026 00:19:20 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:19:20 GMT
USER gradle
# Sat, 12 Dec 2026 00:19:20 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:19:20 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5a37393d7fcbfd5f5f7eddf37bd2c49658be154f6eca0e350a479e482db056f`  
		Last Modified: Sat, 12 Dec 2026 00:09:23 GMT  
		Size: 153.5 MB (153539554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a10ed71f57cbbd4780abd343d25989400ebc3ebca4ed40fb67c120905246ed7a`  
		Last Modified: Sat, 12 Dec 2026 00:19:53 GMT  
		Size: 96.2 MB (96171614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44b654260a11aa7f368010150882df6f1c52d67301d3cc83120c6035b385e931`  
		Last Modified: Sat, 12 Dec 2026 00:19:49 GMT  
		Size: 1.6 KB (1649 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16d4ef4ed836a906fad9ee8bd090b73a0b127881756ffa0731c22eb3a9552526`  
		Last Modified: Sat, 12 Dec 2026 00:19:54 GMT  
		Size: 136.9 MB (136912731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d067f6ea9a73e2ba0e215ae1d6f6570a52540197aa77177cf26707a025addee`  
		Last Modified: Sat, 12 Dec 2026 00:19:49 GMT  
		Size: 54.9 KB (54899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:f88229134991494bf6627afa32858a50e7952f4a49d20527f33f0665e97bb36e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12711612 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94ff890a8008132357b893d433b3d502ffd55ab04c322cf09a35baf44c909c61`

```dockerfile
```

-	Layers:
	-	`sha256:7f04f410e2130a7a345c09c3cc4a096fa4d73ca215cddb41aefe04aa96d26098`  
		Last Modified: Sat, 12 Dec 2026 00:19:49 GMT  
		Size: 12.7 MB (12689947 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:907016c537233c74a8fd8678d07ec0bede5df15526e80d0f4e69841a721074a6`  
		Last Modified: Sat, 12 Dec 2026 00:19:49 GMT  
		Size: 21.7 KB (21665 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk11-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:d1d087eb619b2d542ae7a47b70e9646827c778155015a0f8f7c2dcecf0d14437
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **438.2 MB (438152571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08f37883d160fb2e40ae9c4696baf80afaaa4043e266f407bfd627e76f511fb0`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:57 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:57 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:57 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:57 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Sat, 12 Dec 2026 00:20:04 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:20:04 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:20:04 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:20:04 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:20:04 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:20:04 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:20:04 GMT
ENV GRADLE_VERSION=8.14.9
# Sat, 12 Dec 2026 00:20:04 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sat, 12 Dec 2026 00:20:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:20:07 GMT
USER gradle
# Sat, 12 Dec 2026 00:20:08 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:20:08 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166b09f23d7ece4edfffe0d42d66bc2199b732caf609994b2542a562baedb88e`  
		Last Modified: Sat, 12 Dec 2026 00:10:19 GMT  
		Size: 152.1 MB (152133894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8b38b50f1e1b2a26ed29c0b5690f48752bcf66e475f097a7e745627f2deb787`  
		Last Modified: Sat, 12 Dec 2026 00:20:41 GMT  
		Size: 95.6 MB (95556944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79272de468b7ea4d5ae6480fa92df9b2c3b76fe60e9db2d9d55fb730d6f1a02b`  
		Last Modified: Sat, 12 Dec 2026 00:20:37 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acb973dff966a0e4ac67970b0b1f4bdfa61dc52a122dca65f162b26fabba55f7`  
		Last Modified: Sat, 12 Dec 2026 00:20:43 GMT  
		Size: 136.9 MB (136912729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13ed43d34055b0f8d47e94f8df0cc24f861c8115ae14e0e078d209fae866daa4`  
		Last Modified: Sat, 12 Dec 2026 00:20:37 GMT  
		Size: 59.5 KB (59531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:db11185f621170aaeca010e58c595b705a673561fde7f83590bb071ffc22ca91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12711652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd497fa5f72e781fcdf6e619e19ad645e7cfe645c628491e110c294e077d3605`

```dockerfile
```

-	Layers:
	-	`sha256:a6b6d564cf9bd5305e53105410de3488f25e6753fbf5aba2bb9343e58bbb0cbb`  
		Last Modified: Sat, 12 Dec 2026 00:20:38 GMT  
		Size: 12.7 MB (12689790 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8ab3f9b47c7a94713ba3fae6417c6e3fdf5532b1f00ed37550fd4c644700d0bd`  
		Last Modified: Sat, 12 Dec 2026 00:20:37 GMT  
		Size: 21.9 KB (21862 bytes)  
		MIME: application/vnd.in-toto+json
