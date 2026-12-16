## `gradle:9-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:957a4f269c371ed9943a2aaa0123e3c82ffcd86693675d5d37fa31c60a87fb20
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:78b0bacd33c5cfbb706824fb5fe83fcfa126c55a661ede061e22465e1c1bb6aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **456.5 MB (456533686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8cf05a6db99dcd7107391bfdecc0a8b7f1ca03886c9e2efa15002f9bd35cc96b`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:22:41 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:22:41 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:22:41 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:22:41 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:22:41 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:22:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 16 Dec 2026 04:36:06 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:36:06 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:36:06 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:36:06 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:36:06 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:36:06 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:36:06 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 04:36:06 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 04:36:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:36:09 GMT
USER gradle
# Wed, 16 Dec 2026 04:36:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:36:09 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab8bbe9a53dc23605afaa6d9dfdfa5ec5fac81455f0ffa4aff70f231d72750a0`  
		Last Modified: Wed, 16 Dec 2026 03:23:30 GMT  
		Size: 170.7 MB (170740720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecfe857d15aeca05ba5960f92f2726d0e8264d9261bfd5d2e6c2c9073a6c7610`  
		Last Modified: Wed, 16 Dec 2026 04:36:59 GMT  
		Size: 96.2 MB (96170473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b85257bb6e1069b2398db322e2f7ced230eb8bd85219de8a8e85d731f9335989`  
		Last Modified: Wed, 16 Dec 2026 04:36:55 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c443b239e59fc1d81120c6a8a9501a6948f39f6c7b1ca35d49d5c01ae13f46ed`  
		Last Modified: Wed, 16 Dec 2026 04:37:00 GMT  
		Size: 135.0 MB (134971312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:032ab56b3c43f88fc83b56eb10fad63587bcbbedc71404edee745e11f2e1ff71`  
		Last Modified: Wed, 16 Dec 2026 04:36:55 GMT  
		Size: 25.6 KB (25611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:65ca9a40054bcfd439d0737726914c9314e18e85a25c139dfab26a8b9fc25c7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13089583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5d1619cfc9c66f3f977318094f4ee0de8ce4586d2ac5a66a482097cfbd1acf8`

```dockerfile
```

-	Layers:
	-	`sha256:49a1b116459614a747e1a72ab2b716d49dc00da70a3e23dcba350c7cbc1f7316`  
		Last Modified: Wed, 16 Dec 2026 04:36:56 GMT  
		Size: 13.1 MB (13067932 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c7053e7aaeeec12c7e85c7c0d7306cb59590f0cd8151fa27f254dd40508887d0`  
		Last Modified: Wed, 16 Dec 2026 04:36:55 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:4938135ff284cd0feabfad780ee80f35efc8f6561ef672bff8241f1700a53a01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **453.1 MB (453077813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ff4eaa8b3679c09a6dfa84b203ae49c958c46e6757ad2a7bf442e0b49954302`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:52:25 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:52:25 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:52:25 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:52:25 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:52:25 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:52:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 16 Dec 2026 04:54:50 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:54:50 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:54:50 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:54:50 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:54:50 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:54:50 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:54:50 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 04:54:50 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 04:54:53 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:54:53 GMT
USER gradle
# Wed, 16 Dec 2026 04:54:54 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:54:54 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de99809ed728c6414197b9ac333788fefa7757cf211dc10fc64bcdb0132af36a`  
		Last Modified: Wed, 16 Dec 2026 03:53:20 GMT  
		Size: 169.0 MB (169032857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bbb8b2729a62df998576c3441b19a80ee7ce41f98df31b0e2964e32b792904a`  
		Last Modified: Wed, 16 Dec 2026 04:56:18 GMT  
		Size: 95.6 MB (95554833 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698dcfc5d05f2f104f5b058322533e9ee4ac460f80ec39c50969866d295f398b`  
		Last Modified: Wed, 16 Dec 2026 04:56:14 GMT  
		Size: 1.6 KB (1644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9e59326c8166b82db1b9bf5680f2b357d89952eeb3decd938695c4e4a78f7ab`  
		Last Modified: Wed, 16 Dec 2026 04:56:19 GMT  
		Size: 135.0 MB (134971311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e35e3408c13cfffbe45e0a298acd3d558755b59f814ca95c36a279dd81de07b`  
		Last Modified: Wed, 16 Dec 2026 04:56:14 GMT  
		Size: 29.3 KB (29342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:4a5d0e7d03db644e79ff6d10599b7257f70a6dbf264bb184a23f96888890874f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13088783 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3aa2c5fcdf17e79d79971991cb204c57c65aaab962010a8c2aef69c5ae1113e6`

```dockerfile
```

-	Layers:
	-	`sha256:4c342525423d751675822baf91323780729c617f9d8fa0381e5d7652b17d14de`  
		Last Modified: Wed, 16 Dec 2026 04:56:15 GMT  
		Size: 13.1 MB (13066935 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3827c65688c528141f9ec773a79c2584e3e20a359b0cef761955f7eaa8a58f50`  
		Last Modified: Wed, 16 Dec 2026 04:56:14 GMT  
		Size: 21.8 KB (21848 bytes)  
		MIME: application/vnd.in-toto+json
