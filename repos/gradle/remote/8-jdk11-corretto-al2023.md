## `gradle:8-jdk11-corretto-al2023`

```console
$ docker pull gradle@sha256:13b5865968e230a4f2569d5ed93a284316f97492f33fbdffc168a2d462b572c6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk11-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:b3f8272cee46b8cc35d2b8223e3d8c9aecaebb21ed4bb185331d2c90f7005537
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.3 MB (441334022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86567024870bf420b0ecabc3ee67f7a9c1dca1addc638328efd63bda0f2d6fa6`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:29 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:29 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:29 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:29 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Thu, 17 Dec 2026 22:34:14 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:34:14 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:34:14 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:34:14 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:34:14 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:34:14 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:34:14 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 17 Dec 2026 22:34:14 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 17 Dec 2026 22:34:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:34:16 GMT
USER gradle
# Thu, 17 Dec 2026 22:34:17 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:34:17 GMT
USER root
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c709a4d0a8d8f3e71daf26851b0d49cb71e238a946c5601d575c8df79fc3a474`  
		Last Modified: Thu, 17 Dec 2026 22:11:19 GMT  
		Size: 153.5 MB (153540321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2368052ae35907bdb132d664e25b1e08795d96c6cc5bf35ad0429c82b9a4edf`  
		Last Modified: Thu, 17 Dec 2026 22:35:12 GMT  
		Size: 96.2 MB (96176203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09a2cd4d240b03e03ead2f1fb263e03e82befe32c69906219fac353484855d0b`  
		Last Modified: Thu, 17 Dec 2026 22:35:07 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ccbb76f7e5fa649d2a3adf8f12a37f2b034eb8f809a2894b18517b817bc0130`  
		Last Modified: Thu, 17 Dec 2026 22:35:13 GMT  
		Size: 136.9 MB (136912731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd69d070f27d22fcc17e5ed5d0d7e496b7cad796e17020d43f943e4ce748f2ca`  
		Last Modified: Thu, 17 Dec 2026 22:35:08 GMT  
		Size: 54.9 KB (54904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:a545c73cae2eda97ab69844dd163890f67d8550a462feb1057e9a7f09f743e94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12946371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28cdd80033521fb080cf7437d24f8f9c35ad0d7746082e8f1054009a92bc66d2`

```dockerfile
```

-	Layers:
	-	`sha256:cefcad7df180f0375c4bd6302a38758e1465dab79bcf7adf2bd15e83ad87dd9b`  
		Last Modified: Thu, 17 Dec 2026 22:35:08 GMT  
		Size: 12.9 MB (12924707 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d0ff892f012266362111c53af896ede030ac1ae1cea2672667c23f86e5f9c64`  
		Last Modified: Thu, 17 Dec 2026 22:35:07 GMT  
		Size: 21.7 KB (21664 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk11-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:b4d6a4493a7599f4c175d8b6bab7d1f1c6509635a60c7680d186dc613f6e2fea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **438.2 MB (438180170 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a12acf095930b812a26f9b9de9f61abfdf150fa3a9b0b6ab76ff368674e453c4`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:20 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:20 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:20 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:20 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Thu, 17 Dec 2026 22:34:05 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:34:05 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:34:05 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:34:05 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:34:05 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:34:05 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:34:05 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 17 Dec 2026 22:34:05 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 17 Dec 2026 22:34:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:34:09 GMT
USER gradle
# Thu, 17 Dec 2026 22:34:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:34:10 GMT
USER root
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d40396548b7454d44b9dfc5e84e2e68823562b3226733d66052e1ecfd489990`  
		Last Modified: Thu, 17 Dec 2026 22:11:09 GMT  
		Size: 152.1 MB (152134324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b98c7912b48e8028879e59c58ced337dac5db975089787ac70e86a18a07a37f3`  
		Last Modified: Thu, 17 Dec 2026 22:35:07 GMT  
		Size: 95.6 MB (95560731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e66b4526eda50093b416373f45d16214a7ad0e399fee0db91c93b08983931d0`  
		Last Modified: Thu, 17 Dec 2026 22:35:04 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e4dccc9b610e853b76f6991e05d7e2cca262723a2b15f32dd6c24ade71c7bf1`  
		Last Modified: Thu, 17 Dec 2026 22:35:08 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99dba3778ba9756f2cec752ce8192d230fe209ced699c295e4ae8b29db1aadcf`  
		Last Modified: Thu, 17 Dec 2026 22:35:04 GMT  
		Size: 59.5 KB (59534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:0050a6a0844d4793331caf533638d8f753f98dbb4d6fe5e8dc62b614a28d1017
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12946412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bedf85cd05846e18da00dd0b51ebb2931495f38dd187d37268012e4426c72134`

```dockerfile
```

-	Layers:
	-	`sha256:cd236415db84926978a5624da3bb5a9a3f0a9e654c1a0277dfffa874568b50a9`  
		Last Modified: Thu, 17 Dec 2026 22:35:04 GMT  
		Size: 12.9 MB (12924550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8a149ce68c3a7115da8ea65ae478d8c18f78e6cd545b4062fe9f37f5d73c56fa`  
		Last Modified: Thu, 17 Dec 2026 22:35:04 GMT  
		Size: 21.9 KB (21862 bytes)  
		MIME: application/vnd.in-toto+json
