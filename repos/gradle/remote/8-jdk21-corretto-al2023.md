## `gradle:8-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:585175d8bf55d6fed93468e51f5ed5e8adcc8f08aafc26ad51d8362bd8523d78
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:9c00e6b6184bb96d6f42654dc68f868ecd634671eaab53f274d794a346988e2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **460.8 MB (460845716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5fe44a99f18a4d191a24a4c16f268835e7d4b0be758d4743353409d16c6c147`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:09 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:09 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:09 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:09 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:09 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Fri, 04 Dec 2026 04:10:03 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:10:03 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:10:03 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:10:03 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:10:03 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:10:03 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:10:03 GMT
ENV GRADLE_VERSION=8.14.8
# Fri, 04 Dec 2026 04:10:03 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Fri, 04 Dec 2026 04:10:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:10:07 GMT
USER gradle
# Fri, 04 Dec 2026 04:10:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:10:07 GMT
USER root
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:254fc51d3d43860ba0fe18a6093ce8652c8c86f1cbce8b5d97ce644ec33451c6`  
		Last Modified: Fri, 04 Dec 2026 03:11:30 GMT  
		Size: 170.7 MB (170740362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58b84a1774c2f9b2089d901481454f942463ec6725f1b96bc72b614ac32b45ff`  
		Last Modified: Fri, 04 Dec 2026 04:10:41 GMT  
		Size: 96.0 MB (95983632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace863ca785b559e59612c47de2d287368440f42d495370a70af02f66a615153`  
		Last Modified: Fri, 04 Dec 2026 04:10:38 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f83f7dfc918158014bb1798b795a96f7f23234341dbd993752ae7243ad7ac850`  
		Last Modified: Fri, 04 Dec 2026 04:10:42 GMT  
		Size: 139.5 MB (139499308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64d6efdb3d83a6b3c48fc176e178b0ff2cdc8bab68726fab702978febac478ff`  
		Last Modified: Fri, 04 Dec 2026 04:10:38 GMT  
		Size: 54.9 KB (54903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:29ec06530bc753b48822d6e4c41d02b291d171e888453203b2092968d702b6d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12656417 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe1818d95dce1dcc22dedfc629815b44e3da17b35dd816c82438ec422da9e937`

```dockerfile
```

-	Layers:
	-	`sha256:8d2d958c4e54a4778c8d96f85a6f74d3e79316cfa0c9aa26a5b29ed04773e7d4`  
		Last Modified: Fri, 04 Dec 2026 04:10:38 GMT  
		Size: 12.6 MB (12635394 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:54b1fb394fd77eb815b3659089e94f5ff6a874bcff9a4cdfc53208cf94bfaed3`  
		Last Modified: Fri, 04 Dec 2026 04:10:38 GMT  
		Size: 21.0 KB (21023 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:9e10d656ef0cdd9c8c4e9aaa02ec8ace80032a32e6f7f9d84be36c32836e6648
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **457.4 MB (457432889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93986d96ee1bcc5318623ed1b0bcc899498882b9ed97543ce24c3a1df010e0d1`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:15 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:15 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:15 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:15 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:15 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Fri, 04 Dec 2026 04:09:52 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:09:52 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:09:52 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:09:52 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:09:52 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:09:52 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:09:52 GMT
ENV GRADLE_VERSION=8.14.8
# Fri, 04 Dec 2026 04:09:52 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Fri, 04 Dec 2026 04:09:55 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:09:55 GMT
USER gradle
# Fri, 04 Dec 2026 04:09:56 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:09:56 GMT
USER root
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:804fe1afe7dc591db4c9944817b35386a299c7f38cf7d7f9b4d4222de5a8d84b`  
		Last Modified: Fri, 04 Dec 2026 03:11:38 GMT  
		Size: 169.0 MB (169031789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f7dbd02af26293561ca36ffd7932bc92a36cf7d1f5db489252f03d411129a01`  
		Last Modified: Fri, 04 Dec 2026 04:10:30 GMT  
		Size: 95.4 MB (95391209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:196049f1673e38d4f9840a50b3e5c1f83ca938ead1a9b546398de56287ff0797`  
		Last Modified: Fri, 04 Dec 2026 04:10:26 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15827de29c2182fd9818cd32a8101f57cf03c4ff0b46918fe42dca16c71aa5a8`  
		Last Modified: Fri, 04 Dec 2026 04:10:31 GMT  
		Size: 139.5 MB (139499309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adefd1038a5e1daf0f5ad430bf95ae52e1169bccae2a9eb05c64a0c08ea3d8b5`  
		Last Modified: Fri, 04 Dec 2026 04:10:26 GMT  
		Size: 59.5 KB (59534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:94415c92a6a3548b4bbe1dba58ed020a1d59ed51242982aa31f6ba84af0da323
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12655569 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5dbb6caec44ce5e57d561722cb630e370228bfc98907de882673948f05b4d994`

```dockerfile
```

-	Layers:
	-	`sha256:ea0926c235085b0199d4fd0de5d917c7199d62239aaa8f9115b695a035d155c0`  
		Last Modified: Fri, 04 Dec 2026 04:10:27 GMT  
		Size: 12.6 MB (12634373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7109a909835050e4e49bac24d9287fd07fb225bd55d051425d9c3c4f74bc3253`  
		Last Modified: Fri, 04 Dec 2026 04:10:26 GMT  
		Size: 21.2 KB (21196 bytes)  
		MIME: application/vnd.in-toto+json
