## `gradle:9-jdk27-corretto-al2023`

```console
$ docker pull gradle@sha256:e440da1c830c3de599fa6807dbd5db7a018bd707a80d13f33235e51229197f09
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk27-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:9c2e722414c5a6f59de42d11bcb2c509f25344905df04b466f9cd2d18a61cc80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **477.8 MB (477848997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5eebc706a6a1d18217055b44415f3717c0186aa02849c7c86276ed7997e50b3`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:58 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:13:58 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:13:58 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:58 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:58 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 17 Dec 2026 22:33:55 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:33:55 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:33:55 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:33:55 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:33:55 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:33:55 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:33:55 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 17 Dec 2026 22:33:55 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 17 Dec 2026 22:33:58 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:33:58 GMT
USER gradle
# Thu, 17 Dec 2026 22:33:59 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:33:59 GMT
USER root
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:816c7f31803ce4101271be0e77fb56283bf4d6307a4699763b6296b7556eb9f4`  
		Last Modified: Thu, 17 Dec 2026 22:14:45 GMT  
		Size: 192.0 MB (192024779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:888a73b461820404667ae844a2c022b48cc74946cd9406a2f054b818c6a589ed`  
		Last Modified: Thu, 17 Dec 2026 22:34:49 GMT  
		Size: 96.2 MB (96177419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b90b1e754668842d1addfa6469a839cca4c0775afb213285bed41e21eef439f6`  
		Last Modified: Thu, 17 Dec 2026 22:34:46 GMT  
		Size: 1.6 KB (1649 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33f34ad21129dfc43479c1d21886fc5e2ef0180ba4a560eb55edaea814f49560`  
		Last Modified: Thu, 17 Dec 2026 22:34:50 GMT  
		Size: 135.0 MB (134971313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4215fa398ddc31ed2ab41b19cb7653b1df116a445094bf2c1958e7941da499d1`  
		Last Modified: Thu, 17 Dec 2026 22:34:46 GMT  
		Size: 25.6 KB (25621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:d8127c48b1a22936c55355f8d7ef5e8d2e90b4a60775188a87892de42071a237
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13092925 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:020c295549417329e28e90a9d1c1309b6d0a40c6b86404cd6faf5b059842a23a`

```dockerfile
```

-	Layers:
	-	`sha256:f54e10eca1cf35be378efd715918e7e855767a1ef97bed773477a6d8421cc105`  
		Last Modified: Thu, 17 Dec 2026 22:34:46 GMT  
		Size: 13.1 MB (13071274 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f0681c714e2edd5d106e9f4db01fd02d55a117283c338a1806b888220f16fae`  
		Last Modified: Thu, 17 Dec 2026 22:34:46 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:91c09d063cdfb739e170ba2cf7507a383d2197cb15ff1762b7fea1afdf85d425
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **474.3 MB (474263358 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97baa172d345bc4f34a06abdaadb450309121588e5510ab372876e994c7331fc`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:09 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:14:09 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:14:09 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:14:09 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:14:09 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:14:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 17 Dec 2026 22:33:54 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:33:54 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:33:54 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:33:54 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:33:54 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:33:54 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:33:54 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 17 Dec 2026 22:33:54 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 17 Dec 2026 22:33:57 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:33:57 GMT
USER gradle
# Thu, 17 Dec 2026 22:33:57 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:33:57 GMT
USER root
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c49e07b1b42d3da9eec33d0c4782f09f0cae186d0c0c4e6698ae8ec23b3e08ff`  
		Last Modified: Thu, 17 Dec 2026 22:14:59 GMT  
		Size: 190.2 MB (190191437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da6162f724c02b92cb5cef94bab541f080997ae5961ba4d54a1b13ca6edafd6e`  
		Last Modified: Thu, 17 Dec 2026 22:35:01 GMT  
		Size: 95.6 MB (95558419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a0019cb4722fb4e0b85ebaa57fbf261647740d8ead6d899a1fe80aaf3ee384e`  
		Last Modified: Thu, 17 Dec 2026 22:34:57 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81d2f597a5f694962a1e5eacea617b531d8f78448de2ce1eb8c572b68a5a8d05`  
		Last Modified: Thu, 17 Dec 2026 22:35:02 GMT  
		Size: 135.0 MB (134971316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:326abd25429767df59644eb0da5af8fd70e3f85a31cce302e0d6b9306c52199e`  
		Last Modified: Thu, 17 Dec 2026 22:34:58 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:126e8983e7b6adaa1361865faa4bf57e4615c76fdfc27edec81c4e6c2f8e1afb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13092126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12072c4c3d476f687bbfc510afc6516be5a146500394cda9d31ff18fc143dae8`

```dockerfile
```

-	Layers:
	-	`sha256:b8de5a85bb4690c6e30f9214948686ede7eac30735bc3dd3471245fae39d2920`  
		Last Modified: Thu, 17 Dec 2026 22:34:58 GMT  
		Size: 13.1 MB (13070278 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25ac789c53a356ad63b91b34e0e10d2e88736d9880255a99d6f8f0f890d2435a`  
		Last Modified: Thu, 17 Dec 2026 22:34:57 GMT  
		Size: 21.8 KB (21848 bytes)  
		MIME: application/vnd.in-toto+json
