## `gradle:9-jdk25-corretto-al2023`

```console
$ docker pull gradle@sha256:305a610d025357ac2c652ae1c828f8d54c8a551165bf23b4802507ac9d341f68
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk25-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:75ddc3a531e5ac7794b17a1fabe88e0b527a0a291e660c421b93167fdf45a331
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **475.4 MB (475444955 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc478cc6149f82aa225a3838a1997bb33fc10e02ee39326df0f855b0ee83c987`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:45 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:10:45 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:10:45 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:45 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:45 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 12 Dec 2026 00:18:27 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:18:27 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:18:27 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:18:27 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:18:27 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:18:27 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:18:27 GMT
ENV GRADLE_VERSION=9.9.4
# Sat, 12 Dec 2026 00:18:27 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sat, 12 Dec 2026 00:18:29 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:18:29 GMT
USER gradle
# Sat, 12 Dec 2026 00:18:30 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:18:30 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2e2190527a800f224ce40c35b24493ebd1835596a4ad0782b2a532e975d47c`  
		Last Modified: Sat, 12 Dec 2026 00:11:10 GMT  
		Size: 189.6 MB (189647542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a71685418c030dbc19b46718c87b841c4bad30de79cc9a52b46760182158294d`  
		Last Modified: Sat, 12 Dec 2026 00:19:03 GMT  
		Size: 96.2 MB (96174917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37efab546bd85da07535a633c9f3e6d3d2dcc8391e9ed1d2216776f9e0076ce3`  
		Last Modified: Sat, 12 Dec 2026 00:18:59 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2dfe0d24a0d0ad8f3ba54fefc5ad22a6364fdbed829d0f22aa11f682dd6a3a0`  
		Last Modified: Sat, 12 Dec 2026 00:19:04 GMT  
		Size: 135.0 MB (134971313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1f5fe742c70a70153b93fe37d80594ffc9eeeaa78f396306bb925e71ef1f74`  
		Last Modified: Sat, 12 Dec 2026 00:18:59 GMT  
		Size: 25.6 KB (25613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:873bed5573a05d3e3995cd8160db05ca6711376c0d4e22f81d3c6f3a45e91e20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12737523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:306f79337e9bbd34c56a0239ebd1c500ebb67040851ada6d9d72bf4268e5ad87`

```dockerfile
```

-	Layers:
	-	`sha256:8bbf1b2ae7e8511bcc0195387a33eba0f7887abc14cfc2065e01e86899c61131`  
		Last Modified: Sat, 12 Dec 2026 00:19:00 GMT  
		Size: 12.7 MB (12715254 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:46920e0503bb29fc7cf338041959cd0000a6b7f6abb37aa1f7f927a395d3de6b`  
		Last Modified: Sat, 12 Dec 2026 00:18:59 GMT  
		Size: 22.3 KB (22269 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:97d91b6823d7d9a0941e99481b597e9641e1659fc162be4894c4337aeb6921d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **471.6 MB (471585560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4c3af9bdedae2d7dc3d419cef8bff54d3a5da3c0164f6dd1460f4c3a4fa33af`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:48 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:11:48 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:11:48 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:48 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:48 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 12 Dec 2026 00:19:23 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:19:23 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:19:23 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:19:23 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:19:23 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:19:23 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:19:23 GMT
ENV GRADLE_VERSION=9.9.4
# Sat, 12 Dec 2026 00:19:23 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sat, 12 Dec 2026 00:19:27 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:19:27 GMT
USER gradle
# Sat, 12 Dec 2026 00:19:28 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:19:28 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d83a2a6e0f6f04ccabc121e0b24ed79f1a2dc33a134bb91cc3a856a698ee9ba`  
		Last Modified: Sat, 12 Dec 2026 00:12:17 GMT  
		Size: 187.5 MB (187535210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9af9aa836f210c7fe886d098d30b03e92c78110f689dd3fcff0ffe08234d39de`  
		Last Modified: Sat, 12 Dec 2026 00:20:03 GMT  
		Size: 95.6 MB (95560213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce442dfffbfc7a78ac73ab1c70dea236362360772c086a66852e1881638f728b`  
		Last Modified: Sat, 12 Dec 2026 00:19:59 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c57f219bea5fe3d09351939ba9dcaad42f0205f3046502090e52760d99a4936`  
		Last Modified: Sat, 12 Dec 2026 00:20:04 GMT  
		Size: 135.0 MB (134971317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac47f6d1372d5ce05327021f87029e10f814a242713283ad0773b85c9566ebdc`  
		Last Modified: Sat, 12 Dec 2026 00:19:59 GMT  
		Size: 29.3 KB (29347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:e82f39d2c097488db92bc0605f414856fb40f4128f3335c7e0eac77756fc39c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12736781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d07400ead6064408c19bf8e46659e597062d182004462dde6c2b03ccd2301b8f`

```dockerfile
```

-	Layers:
	-	`sha256:fd252e3d6e95b9a589cd0ab730d07951b45f5b51c7935cae2d42ef79c60bd1d4`  
		Last Modified: Sat, 12 Dec 2026 00:20:00 GMT  
		Size: 12.7 MB (12714292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63761c9d4ad6c4da4e5858714c1324e8e8cf9d761071cf71d35d588693b50ede`  
		Last Modified: Sat, 12 Dec 2026 00:19:59 GMT  
		Size: 22.5 KB (22489 bytes)  
		MIME: application/vnd.in-toto+json
