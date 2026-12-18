## `gradle:9-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:2374b13a8021dcfe72f083a47a0c99aff67b90efeaa4f694bd9f379b71d44c1a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:0e01c66af550045fbd7b2a6c3838725dbf80c543dae89a80dd0979381f5f9356
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **456.6 MB (456571511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08d3d157e5d497ba2762c084516c783e4312932b1a858b68ff18872109125fc5`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:44 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:44 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:44 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:44 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:44 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Thu, 17 Dec 2026 22:33:29 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:33:29 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:33:29 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:33:29 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:33:29 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:33:29 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:33:29 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 17 Dec 2026 22:33:29 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 17 Dec 2026 22:33:32 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:33:32 GMT
USER gradle
# Thu, 17 Dec 2026 22:33:32 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:33:32 GMT
USER root
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21ca03323bab4afda39eb1a211622583665e8e097d6a12e46103083babe0f2d`  
		Last Modified: Thu, 17 Dec 2026 22:13:27 GMT  
		Size: 170.7 MB (170741425 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:320397b20924acafb87875762a8805195a43fe26ca8760cd5ae38642932fb0e4`  
		Last Modified: Thu, 17 Dec 2026 22:34:24 GMT  
		Size: 96.2 MB (96183300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5023c647fa6ff79a8574fb31521c4dd8d818f4b40aef3abf469fbd4c67b5ec9`  
		Last Modified: Thu, 17 Dec 2026 22:34:19 GMT  
		Size: 1.6 KB (1648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d081ce151023c3371b5df2b7670172f9746e3ffb2ac84f1b5ff2b321eaf19140`  
		Last Modified: Thu, 17 Dec 2026 22:34:24 GMT  
		Size: 135.0 MB (134971311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:101c48f754ae9edde4d65ea87493b964dcf6aca4b1c470bf072ca74aed178846`  
		Last Modified: Thu, 17 Dec 2026 22:34:20 GMT  
		Size: 25.6 KB (25611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:ec7f123c50acbd90596aaeaade97b9f18f52db9b14bed03be02d04ed6d3e0ffe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13089585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf17dd9a0e6d2ba71f96e212d0d58fd63a341de20a792a2a5da14d7faaf3742a`

```dockerfile
```

-	Layers:
	-	`sha256:6c6734b045670290f673bcddd073a86dea51da1245d6f0bb08de40d4aa431307`  
		Last Modified: Thu, 17 Dec 2026 22:34:20 GMT  
		Size: 13.1 MB (13067934 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3424e0eaa63a7533db5bec35579e31d7814c11cd97ef5fb2fd1812bf756e61c7`  
		Last Modified: Thu, 17 Dec 2026 22:34:19 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:7d45ecce637841fa29e4f2e179f349790c4de6c0e2326640ecb22588ffe7a47b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **453.1 MB (453106184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4048aa8c5c60b083f1881a35d96b4370b08104b9edd4a80c4263e6fc04d2b8d0`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:48 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:48 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:48 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:48 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:48 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Thu, 17 Dec 2026 22:33:41 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:33:41 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:33:41 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:33:41 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:33:41 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:33:41 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:33:41 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 17 Dec 2026 22:33:41 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 17 Dec 2026 22:33:44 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:33:44 GMT
USER gradle
# Thu, 17 Dec 2026 22:33:45 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:33:45 GMT
USER root
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2066f0ed232203f14f3ce3a05c822592c1dade6f4a2035d0fb600fff55a244e7`  
		Last Modified: Thu, 17 Dec 2026 22:13:36 GMT  
		Size: 169.0 MB (169031714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53229b71c26d50acbb7fcc67638b492f6beec982883f9a7961541083c880973b`  
		Last Modified: Thu, 17 Dec 2026 22:34:42 GMT  
		Size: 95.6 MB (95560958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a9ea9101ad48f251441a773c0458a964c8dc815b2774b0d48ada619405c840b`  
		Last Modified: Thu, 17 Dec 2026 22:34:38 GMT  
		Size: 1.6 KB (1649 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dcc98082fc4d58fdcf0d2dae35a6ee22bf6108d2d0b3325937fb564a611bb68`  
		Last Modified: Thu, 17 Dec 2026 22:34:43 GMT  
		Size: 135.0 MB (134971315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f76d5fc908d3766b64372f1e513264603425f62629f8ea7bacc2aafe35dfd2e5`  
		Last Modified: Thu, 17 Dec 2026 22:34:38 GMT  
		Size: 29.3 KB (29343 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:5d668500d3520e336550b8d98e532a5b40ae6fdeabfb99c039cfd4e327bd14b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13088785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb4c5c4ae2b020c7c662f9519e65669bf8c99275aaaafeae149233f4bfc2b24a`

```dockerfile
```

-	Layers:
	-	`sha256:63c38ee0e86437753f0b108a326119dce80eba086a613598a0fc9aaa07a3d6a8`  
		Last Modified: Thu, 17 Dec 2026 22:34:39 GMT  
		Size: 13.1 MB (13066937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77a062d9a2f2d7fea45677a45a3fe6da9bb63ea512f1435d4cc789a3a4e75d3a`  
		Last Modified: Thu, 17 Dec 2026 22:34:38 GMT  
		Size: 21.8 KB (21848 bytes)  
		MIME: application/vnd.in-toto+json
