## `gradle:9-jdk25-corretto-al2023`

```console
$ docker pull gradle@sha256:1ec4f68360d2dd7f9cab2560460378e0c5082338fd3beb71b2303be3c3191af8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk25-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:67d9784eb58241c3964956a189f453e0a9d8c946eb6b5300df155968da33534d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **475.5 MB (475478777 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39c7af4439d145257ec3cdbe23ae79f84cc6aca301acdc3467d35563780bbd38`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:53 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:23:53 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:23:53 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:53 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sun, 27 Dec 2026 00:10:11 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:10:11 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:10:11 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:10:11 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:10:11 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:10:11 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:10:11 GMT
ENV GRADLE_VERSION=9.9.4
# Sun, 27 Dec 2026 00:10:11 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sun, 27 Dec 2026 00:10:14 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:10:14 GMT
USER gradle
# Sun, 27 Dec 2026 00:10:14 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:10:14 GMT
USER root
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aae8c12e1210459e8b37297d885009c028da05ebe33b75062e49a61f2f986af9`  
		Last Modified: Sat, 26 Dec 2026 23:24:37 GMT  
		Size: 189.6 MB (189648030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15d23ef890630571ae163faf0eb71a45030c637e8c3961df5d1f39ed8eb77047`  
		Last Modified: Sun, 27 Dec 2026 00:11:25 GMT  
		Size: 96.2 MB (96183991 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03638d3f6147a6e5066853bdb954381b1ea5f3f9574f37400139e5e5dca99116`  
		Last Modified: Sun, 27 Dec 2026 00:11:22 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acc4d8904032b408e2eb4f799b08f4d2101428a1e62c9f37d80c67e9c0dda60d`  
		Last Modified: Sun, 27 Dec 2026 00:11:26 GMT  
		Size: 135.0 MB (134971311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79527235935af261265f5a3c06f19927e9da8ca7ad5c78b89be70f40cb05e789`  
		Last Modified: Sun, 27 Dec 2026 00:11:22 GMT  
		Size: 25.6 KB (25613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:f8036e3ad9fc84d44b63138a823dac007c292b4c9ca69e214dc712dcd1b501ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13102376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2caaf6f161041e5491efed03ff9b384aecc713cf1278e8149c1b70dd3f8ea82b`

```dockerfile
```

-	Layers:
	-	`sha256:f08b63b5ee09fe833274cb0b831f3df0fc8661e5c28f30f79ce91220d549d9ad`  
		Last Modified: Sun, 27 Dec 2026 00:11:22 GMT  
		Size: 13.1 MB (13080107 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c273497c1d2dbf55daafa0845f17db6406b8c9ef2323c6d73fdfa759ad4d5147`  
		Last Modified: Sun, 27 Dec 2026 00:11:22 GMT  
		Size: 22.3 KB (22269 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:f221fe3b2d33e5ca4196ba45c2f0a3c5f139be7878eb19a08e93a5e008f911a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **471.6 MB (471612184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fd4056baac8f9624c58bb4b988fbf7dc4c996bd6be7bc0215dc18fe40924761`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:35 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:30:35 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:30:35 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:35 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sun, 27 Dec 2026 00:10:12 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:10:12 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:10:12 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:10:13 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:10:13 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:10:13 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:10:13 GMT
ENV GRADLE_VERSION=9.9.4
# Sun, 27 Dec 2026 00:10:13 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sun, 27 Dec 2026 00:10:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:10:16 GMT
USER gradle
# Sun, 27 Dec 2026 00:10:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:10:16 GMT
USER root
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f04510587286cbc36765bb67cf6a534757ae03aa852bc0e771b12a75620649f3`  
		Last Modified: Sat, 26 Dec 2026 23:31:24 GMT  
		Size: 187.5 MB (187536189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d6e694a2a9ad42886dc76b934b24abc77fa74bf564895aea6dca239a1c07f3a`  
		Last Modified: Sun, 27 Dec 2026 00:11:32 GMT  
		Size: 95.6 MB (95562047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a881f8b49f975ef858db982deb7da5bb4af63d4a874b2b039f9541c76f782b3f`  
		Last Modified: Sun, 27 Dec 2026 00:11:26 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d52bb551937d3262bd3db29dfcaf7db414951a2424d0e0eefd39bed170419a4`  
		Last Modified: Sun, 27 Dec 2026 00:11:33 GMT  
		Size: 135.0 MB (134971313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2616667520982b61a73ebb83f3200acfc6cb3d4493d45f78f66d54d9c2abfeab`  
		Last Modified: Sun, 27 Dec 2026 00:11:26 GMT  
		Size: 29.3 KB (29332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:4ad458042144a1ac4dc712501d5050f83cf8f1dff06099b7a26db3458b346c61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13101635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a223fb608516b65035a4264257e4a0bf516ec15d6f45e8dca472b256704a987`

```dockerfile
```

-	Layers:
	-	`sha256:32bdc85b92d4e59074621e15a96dab82453ea2eabf9331999be18298eced59b5`  
		Last Modified: Sun, 27 Dec 2026 00:11:27 GMT  
		Size: 13.1 MB (13079145 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c94cd19ca0a3ebff6ae46a1ab23d077b976899cd153ab93fe18b6d2968523759`  
		Last Modified: Sun, 27 Dec 2026 00:11:26 GMT  
		Size: 22.5 KB (22490 bytes)  
		MIME: application/vnd.in-toto+json
