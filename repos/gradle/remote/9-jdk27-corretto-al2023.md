## `gradle:9-jdk27-corretto-al2023`

```console
$ docker pull gradle@sha256:06194cacdb5cd0b51a60845c0697e56f87cfdb459a8bbce9efabfa00f2fc26c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk27-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:fc79bb068808669c0cdb3ba8ae939d8e035aa637942d3433b8c40f8998810d3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **477.9 MB (477851042 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4efe71fd233fc7ece504b2a7245959db3308876c3ad77e7f7f03c0a3f9bad91`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:24:38 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:24:38 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:24:38 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:24:38 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:24:38 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:24:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sun, 27 Dec 2026 00:11:00 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:11:00 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:11:00 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:11:00 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:11:00 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:11:00 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:11:00 GMT
ENV GRADLE_VERSION=9.9.4
# Sun, 27 Dec 2026 00:11:00 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sun, 27 Dec 2026 00:11:02 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:11:02 GMT
USER gradle
# Sun, 27 Dec 2026 00:11:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:11:03 GMT
USER root
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48329221872f71a4ed5e692e630887ed11cc6c1f4598d9b0d1e575a44674014a`  
		Last Modified: Sat, 26 Dec 2026 23:25:24 GMT  
		Size: 192.0 MB (192023616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac5e8a5af38836d902e9fede848b0aa47c633820e63e9994e61cb839a376b673`  
		Last Modified: Sun, 27 Dec 2026 00:11:59 GMT  
		Size: 96.2 MB (96180668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46aefc546116ea8b69d19599fa7d5ac8cd70925fa7a2f4214245ffa2bccc5784`  
		Last Modified: Sun, 27 Dec 2026 00:11:55 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01c008e767b96d2edf3ba58b100c7c18c8ec236abd3e447034ea438d30fc6c09`  
		Last Modified: Sun, 27 Dec 2026 00:12:00 GMT  
		Size: 135.0 MB (134971310 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46c74bab84070af542ec2a8d812c91a48d8400108f00755ea65d1c99b4a9b352`  
		Last Modified: Sun, 27 Dec 2026 00:11:55 GMT  
		Size: 25.6 KB (25617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:4ca195bb3bf66fdc4bcfa2f4d2df4d0bc9394c30d96f60d164dfd0c190ecaece
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13092925 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e736c64884c25acd44dec3be2cb8470b8c78322a3287d1ccc3f0db83087b7c1`

```dockerfile
```

-	Layers:
	-	`sha256:e58fe3ae46439f93262a367ce935676ed0d7b7e8fbb62d02936042f23280429b`  
		Last Modified: Sun, 27 Dec 2026 00:11:56 GMT  
		Size: 13.1 MB (13071274 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:56f8b5dc0d4e2a49159cdb589f20998370805e757c184155e27c6ea5be85ff72`  
		Last Modified: Sun, 27 Dec 2026 00:11:55 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:221806efd1cd243dede6d3a544f9dacbb29472ae7e6ee46aaee7da80e86fabb4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **474.3 MB (474264365 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79c2aaf7e32f4b0eebb6bb57a9950404144a4d9e868a7195446682ebf3fbcf82`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:31:45 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:31:45 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:31:45 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:31:45 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:31:45 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:31:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sun, 27 Dec 2026 00:10:48 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:10:48 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:10:48 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:10:49 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:10:49 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:10:49 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:10:49 GMT
ENV GRADLE_VERSION=9.9.4
# Sun, 27 Dec 2026 00:10:49 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sun, 27 Dec 2026 00:10:51 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:10:51 GMT
USER gradle
# Sun, 27 Dec 2026 00:10:52 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:10:52 GMT
USER root
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ea879e417866ce7840f9c133b9e52f1f20d1e18e3d259a13a077d13c29ec0a5`  
		Last Modified: Sat, 26 Dec 2026 23:32:37 GMT  
		Size: 190.2 MB (190192629 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36fd45115981e75bae4810232b89ee000ae17f373a267b082684ad56ff9f6f3b`  
		Last Modified: Sun, 27 Dec 2026 00:11:53 GMT  
		Size: 95.6 MB (95557774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d4304415c06f6b36ea17fd2abd05debd3d190705277bd3953c1a7eb78bb8fb3`  
		Last Modified: Sun, 27 Dec 2026 00:11:49 GMT  
		Size: 1.6 KB (1650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32a2a73fb3cc5b5652aa496a77e8505d377207f7261f6ec5b427f1ef73d8c30`  
		Last Modified: Sun, 27 Dec 2026 00:11:53 GMT  
		Size: 135.0 MB (134971311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e58be8de6c7baf5088e14b7f2fc234523b71c5154f62faec698874f861d2ba5`  
		Last Modified: Sun, 27 Dec 2026 00:11:49 GMT  
		Size: 29.3 KB (29343 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:cb9d106a0d87188274214883fa69ccbacc8e222063c5af10cd99a6bc470c1a80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13092126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6daf3f9bf69ae6c758c1c52d887fd462f5baf20e796fbfb53de2cb8590af2d0d`

```dockerfile
```

-	Layers:
	-	`sha256:32dbf375779aff90ec09e6bfee67d403d0fd08b248fc530a9192b074820a43f4`  
		Last Modified: Sun, 27 Dec 2026 00:11:49 GMT  
		Size: 13.1 MB (13070278 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c7c1d54da641d624738e6841dec7474636584f47fc9e8dced253e17d84e2f355`  
		Last Modified: Sun, 27 Dec 2026 00:11:48 GMT  
		Size: 21.8 KB (21848 bytes)  
		MIME: application/vnd.in-toto+json
