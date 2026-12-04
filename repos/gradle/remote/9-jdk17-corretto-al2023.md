## `gradle:9-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:cc80e497be554f59b9f2e8cdfe67023b693e9d6a662663fcd9be96a82681a0fc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:55137360d7a0460d0a581cd12379dea3c6f457b93723ebac056193e58c97efd2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **442.9 MB (442883181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d09b2d2d07a0ec392935378017f3b3a7434d039af089b6955ac18b8f726345a3`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:25 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:25 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:25 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:25 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:25 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Fri, 04 Dec 2026 04:09:49 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:09:49 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:09:49 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:09:50 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:09:50 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:09:50 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:09:50 GMT
ENV GRADLE_VERSION=9.9.3
# Fri, 04 Dec 2026 04:09:50 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Fri, 04 Dec 2026 04:09:53 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:09:53 GMT
USER gradle
# Fri, 04 Dec 2026 04:09:53 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:09:53 GMT
USER root
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8110f5b760e7e7f305dc1af789ce6444932301f24f3c4f75436275671888685d`  
		Last Modified: Fri, 04 Dec 2026 03:10:46 GMT  
		Size: 157.4 MB (157429289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66c748b9617f9aa98d322dc8f24dee80ad81605b8ca02b3499d1ea24e4481373`  
		Last Modified: Fri, 04 Dec 2026 04:10:24 GMT  
		Size: 96.0 MB (95990142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a67724a430593ee6389af7ee8f93302b4f1c48338c549f8eee5634888b9fa183`  
		Last Modified: Fri, 04 Dec 2026 04:10:20 GMT  
		Size: 1.6 KB (1643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09caca861e5c8c608f8728c707a72a33c5d6a2acdfcbf466d1f7c694867a3fab`  
		Last Modified: Fri, 04 Dec 2026 04:10:26 GMT  
		Size: 134.9 MB (134870634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0078bd9c0b1b56c57c629163c4a883919cbc70165b5dab3cf47daaf4e8b3dfe`  
		Last Modified: Fri, 04 Dec 2026 04:10:20 GMT  
		Size: 25.6 KB (25607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:8c8e82ef48253fa2a27c2bbf724b6759acf68330c4b627b5a960f11899d9ca8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12690500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93477f0c17769a33002c84c71227357dfde2d65268beefb3f3fd0ab2ce57ed67`

```dockerfile
```

-	Layers:
	-	`sha256:8d5e432121eb3d88265034deeedce33ad35790f8ccccc845284eec7bc616b8c2`  
		Last Modified: Fri, 04 Dec 2026 04:10:21 GMT  
		Size: 12.7 MB (12669003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cc605d1e272fc5647e1222ffb5cac63c2f8ff605cee8c40afb723931db40d54`  
		Last Modified: Fri, 04 Dec 2026 04:10:20 GMT  
		Size: 21.5 KB (21497 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:3ca5c55c06fc5a3739be05f06aa295fc8d1bb8b6153695579454ebff6fd59890
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **440.0 MB (440036999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7ac5040b65cd2a4228d5017c2f80526001a53f6f4d318a3714b003b097b3750`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:34 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:34 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:34 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:34 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:34 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Fri, 04 Dec 2026 04:09:42 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:09:42 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:09:42 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:09:42 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:09:42 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:09:42 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:09:42 GMT
ENV GRADLE_VERSION=9.9.3
# Fri, 04 Dec 2026 04:09:42 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Fri, 04 Dec 2026 04:09:45 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:09:45 GMT
USER gradle
# Fri, 04 Dec 2026 04:09:46 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:09:46 GMT
USER root
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57f918889f72c007e2f242909b6f550ee72c01f626fdcd5741b96d32e0736a25`  
		Last Modified: Fri, 04 Dec 2026 03:10:56 GMT  
		Size: 156.3 MB (156291151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f999ed5e4eb0c8d6636c3ea67e8607aeb1953f429b4249181bad0ea1652fd8d`  
		Last Modified: Fri, 04 Dec 2026 04:10:19 GMT  
		Size: 95.4 MB (95394823 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02d139b29348a02e99bbbb225e7497bb449758609e0d0dd62896a75fab32ceb2`  
		Last Modified: Fri, 04 Dec 2026 04:10:15 GMT  
		Size: 1.6 KB (1642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e3779ffdc21a6f7ac6f6ea2d8a15edc59cf81c2f97514663298c82331cbd0b9`  
		Last Modified: Fri, 04 Dec 2026 04:10:20 GMT  
		Size: 134.9 MB (134870636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cac17ed201e34f9726b2668aac577a717d2abb71ac874870dfcf6fef09fe3926`  
		Last Modified: Fri, 04 Dec 2026 04:10:15 GMT  
		Size: 29.3 KB (29346 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:e7b03e77385f0e8dcc5a7c6a4dd6144baf2a2dc24faea9de1d82303ec45e5bde
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12689697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:952af67adc0846182c17a9ad6b74a881fe5d7bb314c93561469f774fea9a9a28`

```dockerfile
```

-	Layers:
	-	`sha256:ed9b0911224bfd42944e04f214720b586cdfee54d2b7c0aaa7eb34e90e3b01a0`  
		Last Modified: Fri, 04 Dec 2026 04:10:16 GMT  
		Size: 12.7 MB (12668003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fcffc2eb793c1a22b07cd2a43d1795a65c68bf469619b51e24208cd49d0316df`  
		Last Modified: Fri, 04 Dec 2026 04:10:15 GMT  
		Size: 21.7 KB (21694 bytes)  
		MIME: application/vnd.in-toto+json
