## `gradle:9-jdk27-corretto-al2023`

```console
$ docker pull gradle@sha256:17558288188e084229f9cfd6fa3c4919e2e93090bcffbee8b88316269a5a71e3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk27-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:f2c853d4bee69938e6fa03681a0da6184246abe87ab38fbee031d5a0378b866c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **477.8 MB (477821161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebedb164fa15f3af349a8ac455aecdf5fc6ad6544835434c1297d727a7fca4bb`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:18 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:11:18 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:11:18 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:18 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:18 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:18 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sat, 12 Dec 2026 00:18:57 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:18:57 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:18:57 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:18:57 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:18:57 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:18:57 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:18:57 GMT
ENV GRADLE_VERSION=9.9.4
# Sat, 12 Dec 2026 00:18:57 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sat, 12 Dec 2026 00:19:00 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:19:00 GMT
USER gradle
# Sat, 12 Dec 2026 00:19:01 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:19:01 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c1071f386334f7918dd14e72a9f66087f87d0b1a61d261c41486a4bb8f7106`  
		Last Modified: Sat, 12 Dec 2026 00:11:44 GMT  
		Size: 192.0 MB (192023963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:459686578fddae46f66b641288bee157a3129915cda9aa0ac8cce01047f17c55`  
		Last Modified: Sat, 12 Dec 2026 00:19:34 GMT  
		Size: 96.2 MB (96174701 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b9009072ed7f8dde72a5fd61e5ac612b44b434b50bfcbf6f3f5721d2ad2157c`  
		Last Modified: Sat, 12 Dec 2026 00:19:30 GMT  
		Size: 1.6 KB (1648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:053e9bdbd29eab13bd402e1f1e5c6cdc9c216047515649873f4b68b7efc30044`  
		Last Modified: Sat, 12 Dec 2026 00:19:35 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c3c43660ab7fd5178e092bbe1a00c5a6d758a2562ae52455ca7968147050d81`  
		Last Modified: Sat, 12 Dec 2026 00:19:30 GMT  
		Size: 25.6 KB (25612 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:9b254e595f587350cca32a7cc68825c2160c58d0cab53bf07748a9e1afea65eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12728072 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69191e7521d050a00804d95665903ed91866343384c4599f14c4ee3082478a7a`

```dockerfile
```

-	Layers:
	-	`sha256:b9d3039bfd0ec691a14aca67075dc7545ef216001844379cafa856f0e8e51d1c`  
		Last Modified: Sat, 12 Dec 2026 00:19:31 GMT  
		Size: 12.7 MB (12706421 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f66952b6d897b5a954e97d2b86b968e9f689f759732955dc88c6469d8f6b3f99`  
		Last Modified: Sat, 12 Dec 2026 00:19:30 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:4adcac701931190d40f72f35348589c522707a0d4bc57116286441e50d53f215
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **474.2 MB (474234548 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a130cfd3a34e4a39b44c3f368fd0a2f0efc0cec1ac6cddd217e82c4fe095211b`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:12:19 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:12:19 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:12:19 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:12:19 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:12:19 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:12:19 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sat, 12 Dec 2026 00:19:37 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:19:37 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:19:37 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:19:37 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:19:37 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:19:37 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:19:37 GMT
ENV GRADLE_VERSION=9.9.4
# Sat, 12 Dec 2026 00:19:37 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sat, 12 Dec 2026 00:19:40 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:19:40 GMT
USER gradle
# Sat, 12 Dec 2026 00:19:40 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:19:40 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f968aa42f38d8e093dd366357af2df741779f72434b9fe58985682850329af20`  
		Last Modified: Sat, 12 Dec 2026 00:12:44 GMT  
		Size: 190.2 MB (190190301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8f3a89fe983b23ad569ef04791178ad449f1251b872707a90f7ecfc2a6d7e02`  
		Last Modified: Sat, 12 Dec 2026 00:20:15 GMT  
		Size: 95.6 MB (95554123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80d7391be5a9ecb7acf6308b8120e9930433f62dc3fc8f6088d1b7536add737`  
		Last Modified: Sat, 12 Dec 2026 00:20:11 GMT  
		Size: 1.6 KB (1648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:216f065642264663ac875eea556a90b1cfb5998e29238ab869ace207eeb554db`  
		Last Modified: Sat, 12 Dec 2026 00:20:16 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91842a9358b2ef4477b1b52462631cdb86127b63ae4b911aef82cafafb4d057c`  
		Last Modified: Sat, 12 Dec 2026 00:20:11 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:f090f43bc13ee518e79515a155a1c067c2eb91f365a08bd7c4ac974234707060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12727271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b011db553e85a3e91d46b6873280d40e7a99d338234348d37280248a611d2e4a`

```dockerfile
```

-	Layers:
	-	`sha256:121c705b8ad4277408b3ec62a1e8dc0c721ca1f407d840515f84a07120369e24`  
		Last Modified: Sat, 12 Dec 2026 00:20:12 GMT  
		Size: 12.7 MB (12705425 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0fecd217389e990f6d5fc36a21ef1cf5e7dcb7857b10ea9006c7202217f2f029`  
		Last Modified: Sat, 12 Dec 2026 00:20:11 GMT  
		Size: 21.8 KB (21846 bytes)  
		MIME: application/vnd.in-toto+json
