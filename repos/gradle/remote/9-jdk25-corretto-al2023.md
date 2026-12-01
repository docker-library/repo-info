## `gradle:9-jdk25-corretto-al2023`

```console
$ docker pull gradle@sha256:7d810e7b28be344f5a11d6b0f26731d038f9abefb55e2b91082b5872f673bde7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk25-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:926543b9bd7b37c06b0b0c6e8c2f220767fa5f6f4d6f36563c190337e7c49ff0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **475.1 MB (475102961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b07d9be7cd21f619acc20f923ff50f47220cfcad5455fcb80d82714366337edd`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:11:25 GMT
ARG version=25.0.5.1.2-1
# Mon, 23 Nov 2026 21:11:25 GMT
ARG resource_version=25.0.5.1.2
# Mon, 23 Nov 2026 21:11:25 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:11:25 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:11:25 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:11:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Mon, 30 Nov 2026 21:40:26 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:40:26 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:40:26 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:40:26 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:40:26 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:40:26 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:40:26 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:40:26 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:40:48 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:40:48 GMT
USER gradle
# Mon, 30 Nov 2026 21:40:48 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:40:48 GMT
USER root
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a1b6c2b650cdf38f05282d1aea6d2169a21b4bd145754596610ed2ce67d90c`  
		Last Modified: Mon, 23 Nov 2026 21:11:49 GMT  
		Size: 189.6 MB (189647744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14495ab5ecb944cce4537d5dcf7d16afd497d43e93175c330653ae92d3c4204c`  
		Last Modified: Mon, 30 Nov 2026 21:41:20 GMT  
		Size: 96.0 MB (95992121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0081f41d8666c633f6d7eb830be8b3799fa5d4ed9ffa3bf96082e05842fe127`  
		Last Modified: Mon, 30 Nov 2026 21:41:15 GMT  
		Size: 1.6 KB (1642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fe76be46a698b20dcd3661ab020cbde0dccd2f6d614f52a8589ee0e9edb9062`  
		Last Modified: Mon, 30 Nov 2026 21:41:20 GMT  
		Size: 134.9 MB (134870638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:088a98aa2ef9b4a8cdb7fe58ad7fb19af1c9182b462eebf84f9c331d3564534c`  
		Last Modified: Mon, 30 Nov 2026 21:41:16 GMT  
		Size: 25.6 KB (25615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:8dbc045e610bce6038bb33ecb950a8780746a453ac745a5e5aeb8cc77d5573b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12705876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b60626c53a3063ba2e96b88126c04b6355f3960d9ec7e0320fd5699208e687d`

```dockerfile
```

-	Layers:
	-	`sha256:ec7939d171402205a99e7444133221aa28c2e95cc200f1ce908435b8611a0750`  
		Last Modified: Mon, 30 Nov 2026 21:41:16 GMT  
		Size: 12.7 MB (12683608 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a6b0bfefd8596b7749491ea9cc0faec84b0a3b3e69789c1b1105b909e2a7e90`  
		Last Modified: Mon, 30 Nov 2026 21:41:15 GMT  
		Size: 22.3 KB (22268 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:be851c796082192f1f25022bc3589a9df7f3cf3ddbd907b5e87c478bef9a6555
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **471.3 MB (471279580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79cea242accc2073dc94c92846d15394ee506164b99be2e3266d38471bdf2262`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:12:01 GMT
ARG version=25.0.5.1.2-1
# Mon, 23 Nov 2026 21:12:01 GMT
ARG resource_version=25.0.5.1.2
# Mon, 23 Nov 2026 21:12:01 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:12:01 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:12:01 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:12:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Mon, 30 Nov 2026 21:29:59 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:29:59 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:29:59 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:30:00 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:30:00 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:30:00 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:30:00 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:30:00 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:30:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:30:03 GMT
USER gradle
# Mon, 30 Nov 2026 21:30:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:30:03 GMT
USER root
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b406688ee00fd400c56ad12e24ded075440fcfeda6a064bc506f8bca3bc1262`  
		Last Modified: Mon, 23 Nov 2026 21:12:28 GMT  
		Size: 187.5 MB (187535191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5343562f427be50e68598fce35539cc504ee5bd2405d6061938504b042892b2b`  
		Last Modified: Mon, 30 Nov 2026 21:30:38 GMT  
		Size: 95.4 MB (95393156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa634fcf6e84b441b84bc5a62670fb8e068196e353df5bfb89edfafe5bc10f5`  
		Last Modified: Mon, 30 Nov 2026 21:30:35 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfe82f361de425660d7b090b6e1c66f6076901691f75070bdb6a77666de391a6`  
		Last Modified: Mon, 30 Nov 2026 21:30:39 GMT  
		Size: 134.9 MB (134870636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d03564fc5843952b3c2069d7fc8f4036f3f0554537c5a34904f73f7575e2651`  
		Last Modified: Mon, 30 Nov 2026 21:30:34 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:43b70d740e6fbcd01a3b91bcd3bad1c747bbc073651e70ecca06d9c90de8c088
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12705136 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fba206ef495d5286b03244915794a60c6d96f32411f5c4aa9fd9fb1244b52cc`

```dockerfile
```

-	Layers:
	-	`sha256:a76bd72508717a0303d31ff5b5c161ec937dc9040d241de02e44b4a08710b074`  
		Last Modified: Mon, 30 Nov 2026 21:30:35 GMT  
		Size: 12.7 MB (12682646 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:578688cb215f9c99e853cec5eb25df1178dfe4c5c62c44892bb0308a2850b433`  
		Last Modified: Mon, 30 Nov 2026 21:30:35 GMT  
		Size: 22.5 KB (22490 bytes)  
		MIME: application/vnd.in-toto+json
