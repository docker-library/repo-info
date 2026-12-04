## `gradle:8-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:7694ad9a0a7a0ed2ed491c338871092449983507944bd13c904339e52b983756
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:a2d397a186953529e94317ac28648acf58688549faecb60e3a51033825f70fbf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **447.5 MB (447541052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ded25fc0d20d289fc279e3f5df6a0b21f970987f0388987597c0ebd82d7be03`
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
# Fri, 04 Dec 2026 04:10:12 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:10:12 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:10:12 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:10:12 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:10:12 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:10:12 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:10:12 GMT
ENV GRADLE_VERSION=8.14.8
# Fri, 04 Dec 2026 04:10:12 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Fri, 04 Dec 2026 04:10:15 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:10:15 GMT
USER gradle
# Fri, 04 Dec 2026 04:10:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:10:16 GMT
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
	-	`sha256:2b7286da9081b287d31c417b3cb6abc5e21e744e6debd3243f3d14b38bca8514`  
		Last Modified: Fri, 04 Dec 2026 04:10:48 GMT  
		Size: 96.0 MB (95990046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c3b05ce228ec143b6a2e2eff6569a9f33d459106a0f6001d5c4e7416a0d2efb`  
		Last Modified: Fri, 04 Dec 2026 04:10:44 GMT  
		Size: 1.6 KB (1644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abaddf1d44f66093f2016910274831433939f10d3852e056c156858e216f90d6`  
		Last Modified: Fri, 04 Dec 2026 04:10:49 GMT  
		Size: 139.5 MB (139499308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:689fdcce05b69716025d72a86706e5f8133318be39ad9a3cd919f2633dddf940`  
		Last Modified: Fri, 04 Dec 2026 04:10:44 GMT  
		Size: 54.9 KB (54899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:5e5e4aa5c064d51655b67d71ae6d91baad83ec681ca8a9b54e9ff57ba0115633
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12653833 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a977e0fff5060e1285fd46f26d2eab1b0df9aceaa146853c684b8e656e670786`

```dockerfile
```

-	Layers:
	-	`sha256:07b78029021f20974592cdd722f783f1cf5ac994e7b335df06ac263e17c24578`  
		Last Modified: Fri, 04 Dec 2026 04:10:44 GMT  
		Size: 12.6 MB (12632968 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6fcd78b28b648c5da4b5df71adbd83960f4c3626c6ff88e25b2020e383d29cde`  
		Last Modified: Fri, 04 Dec 2026 04:10:44 GMT  
		Size: 20.9 KB (20865 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:f560f010382b70fda425c7694447d8bc5297fdbaa6c88a752a88b1989c758f21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **444.7 MB (444696197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d38843a920e77507426478a7be3f4a6b260ca39ea70f2abae7dc7187307225c9`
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
# Fri, 04 Dec 2026 04:09:51 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:09:51 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:09:51 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:09:51 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:09:51 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:09:51 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:09:51 GMT
ENV GRADLE_VERSION=8.14.8
# Fri, 04 Dec 2026 04:09:51 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Fri, 04 Dec 2026 04:09:54 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:09:54 GMT
USER gradle
# Fri, 04 Dec 2026 04:09:55 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:09:55 GMT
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
	-	`sha256:39f9f6c5bb44c692c67888e563bc20f2b964f9d67dc95e96a758c0b7bd230450`  
		Last Modified: Fri, 04 Dec 2026 04:10:29 GMT  
		Size: 95.4 MB (95395160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c439ff4e659f2abfa1afaa83c90df227cbe25583dc861a7500e84431a9d947b7`  
		Last Modified: Fri, 04 Dec 2026 04:10:25 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52dfa5f68371c384233495b58618188ad6eef0fc43b25db4817082b17a8bc465`  
		Last Modified: Fri, 04 Dec 2026 04:10:29 GMT  
		Size: 139.5 MB (139499313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0375314501aa807b17d8ad4d296b2aed9772b95aa3d21e958927a4f860c39771`  
		Last Modified: Fri, 04 Dec 2026 04:10:25 GMT  
		Size: 59.5 KB (59527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:ee1067f59e724bfb6b0602eb7606e2464ac3ca34ca66dcef65c55f8903c5b28b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12652982 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67dd09b37645e89e1074841bcb4281f395e051e6dce1b1ef6637fc801a705872`

```dockerfile
```

-	Layers:
	-	`sha256:e86c5f1a47448b25a3b91863d49bff915b320610c648624f2e8b1fe266bd0fd0`  
		Last Modified: Fri, 04 Dec 2026 04:10:25 GMT  
		Size: 12.6 MB (12631944 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f7e3de91585bb390e45c5465df6d07995384f22e4100b450f24fb1175fd804ef`  
		Last Modified: Fri, 04 Dec 2026 04:10:25 GMT  
		Size: 21.0 KB (21038 bytes)  
		MIME: application/vnd.in-toto+json
