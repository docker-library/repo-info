## `gradle:9-jdk25-corretto-al2023`

```console
$ docker pull gradle@sha256:168ec6786cf2c5fca3fcb534921ed7bbe540a2dfdab17651b8a141e7bfae64a0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk25-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:a694f94cb5c00b4453f047a3d20ab8f138ca2b714a67920adaac35e29bd3bac1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **475.5 MB (475479218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63af30010b3b828bf8f6dcc1b9586ef08f1d464e4a857975703eb65d590c2072`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:11 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:11 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:11 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 22:33:07 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:33:07 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:33:07 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:33:07 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:33:07 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:33:07 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:33:07 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 17 Dec 2026 22:33:07 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 17 Dec 2026 22:33:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:33:09 GMT
USER gradle
# Thu, 17 Dec 2026 22:33:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:33:10 GMT
USER root
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c2688c3771fc6b08c1e97089280057fe8a436768591bc1ec6ef9feab52d0eb6`  
		Last Modified: Thu, 17 Dec 2026 22:13:58 GMT  
		Size: 189.6 MB (189647914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e68d7b2aa9f696b07ceb2ff737fca4347bd5d123b5e99cb98b1b91457360d14`  
		Last Modified: Thu, 17 Dec 2026 22:34:01 GMT  
		Size: 96.2 MB (96184511 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a636bbfc4e676c4662b1d99d6c8a22874c1c040f04c9c063defdb9683cbba90`  
		Last Modified: Thu, 17 Dec 2026 22:33:57 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dba80675e492316db2e77b6965c64b0abc1743f5de4e9e302e9fe537e82bb18`  
		Last Modified: Thu, 17 Dec 2026 22:34:02 GMT  
		Size: 135.0 MB (134971311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd0b96dff050ec9c8e9195829dedb8f812cf2e4792570ed6bbba59d016e3525`  
		Last Modified: Thu, 17 Dec 2026 22:33:57 GMT  
		Size: 25.6 KB (25620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:286286344c76c1936258fc28775a9f85d9ce1a0424f5b972ad676d8ec86c3d7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13102376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26d97f1358e57824fc5067f0108c342422994b58f436324be53ef688553fb66f`

```dockerfile
```

-	Layers:
	-	`sha256:98f69a9b0243c4cc5e7a269e3a60e345e7b10c431cfe06184f7a13f15cd7f8bc`  
		Last Modified: Thu, 17 Dec 2026 22:33:58 GMT  
		Size: 13.1 MB (13080107 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca72f7b8e17d12abfbdc0b38467be09fa904e13034155228d1fe3d41d49b837c`  
		Last Modified: Thu, 17 Dec 2026 22:33:57 GMT  
		Size: 22.3 KB (22269 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:41bd2ccc87397e9b0e384dced719dad354e7ded83aae3f9d8e46d0a9ecfd7455
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **471.6 MB (471603274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4539342fc59646c551cfdb04b5d10dfcfbe1d35e1e7e3cf90a78c9913bb7a29e`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:11 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:11 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:11 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 22:33:15 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:33:15 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:33:15 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:33:15 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:33:15 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:33:15 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:33:15 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 17 Dec 2026 22:33:15 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 17 Dec 2026 22:33:26 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:33:26 GMT
USER gradle
# Thu, 17 Dec 2026 22:33:27 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:33:27 GMT
USER root
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9829c9bc6e17631d3ec6f0f7387d56ec403771aea7706ef31a3950fa064e42d4`  
		Last Modified: Thu, 17 Dec 2026 22:14:02 GMT  
		Size: 187.5 MB (187534269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:414e1a8ecf0148240ee21eeadbe64c173101ba1880542283762511ba370dfb53`  
		Last Modified: Thu, 17 Dec 2026 22:34:25 GMT  
		Size: 95.6 MB (95555491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f93e5c671168e31cd55b9799670cd52456fb8889bdc9eefca0cdb9fcf102655b`  
		Last Modified: Thu, 17 Dec 2026 22:34:21 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80def200a58f5616a240f6f0de04495853f1c7755b2a67091252135102cde891`  
		Last Modified: Thu, 17 Dec 2026 22:34:26 GMT  
		Size: 135.0 MB (134971312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db647bc12dcbe51527d890cbb71f963f01983c2fa9a517e9aa96c7f3ed138479`  
		Last Modified: Thu, 17 Dec 2026 22:34:21 GMT  
		Size: 29.4 KB (29350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:3c5b11e4bae51b57f73b60ed9c5c3e8521f978aa4557653584124b4e04a2297c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13101635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57158fcef6020dc3a318f39edde8a217d46b8fd5a523ec169d30a188e857b205`

```dockerfile
```

-	Layers:
	-	`sha256:c9b5137748e666e8a219966836c416d1c2f7c8af071aa9b12d0850966f2466e5`  
		Last Modified: Thu, 17 Dec 2026 22:34:22 GMT  
		Size: 13.1 MB (13079145 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff99f28b8a083714bc5c1a8fcc73fa264097b18cf4d8b925cbfab54b211b09b4`  
		Last Modified: Thu, 17 Dec 2026 22:34:21 GMT  
		Size: 22.5 KB (22490 bytes)  
		MIME: application/vnd.in-toto+json
