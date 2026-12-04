## `gradle:9-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:9954fca6a8db1a49f39d58102a8a7d7f02e503fa8234e731c2cc088b504095d0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:86551832eece7cb39333ca37fc61c54ba7de922eebd07b214ad3997160f75cb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **456.2 MB (456187767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da65c3fb2ed15c0239b6a770e435c8ad1cdebcaaa5643f827a84f8d161236e75`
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
# Fri, 04 Dec 2026 04:09:36 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:09:36 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:09:36 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:09:36 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:09:36 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:09:36 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:09:36 GMT
ENV GRADLE_VERSION=9.9.3
# Fri, 04 Dec 2026 04:09:36 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Fri, 04 Dec 2026 04:09:39 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:09:39 GMT
USER gradle
# Fri, 04 Dec 2026 04:09:40 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:09:40 GMT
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
	-	`sha256:583b4efceb6d38ddd80094ed8c14051dae400e6be2d1c622181ea15b8d3a6874`  
		Last Modified: Fri, 04 Dec 2026 04:10:15 GMT  
		Size: 96.0 MB (95983646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:766f3dbbbe720aa810a92ecbafab4af0e8b2fc697944be3b9444edba95b2e7a0`  
		Last Modified: Fri, 04 Dec 2026 04:10:10 GMT  
		Size: 1.6 KB (1642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a77d663664e897ac835abe7df39ff16284ffd5c3c764b4bc24a095e83874e0d6`  
		Last Modified: Fri, 04 Dec 2026 04:10:16 GMT  
		Size: 134.9 MB (134870628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e0c90b70c1353c9aae0c0c18756f9766f9b43984c903b9c388057ab25463044`  
		Last Modified: Fri, 04 Dec 2026 04:10:11 GMT  
		Size: 25.6 KB (25623 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:63dc59ccaf607e49c061f997805240995ef54291098236eb5f58bf323838b0f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12693080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03f34bec7113095b7920de555587d736c23b1ee6487f2cfdb2254bb6efce2fbf`

```dockerfile
```

-	Layers:
	-	`sha256:01a9aa2004fe38d2b23c2961cc61fa30a88779bd85134e6b4ae78c11ee837a34`  
		Last Modified: Fri, 04 Dec 2026 04:10:11 GMT  
		Size: 12.7 MB (12671429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8737f1d877aa06f63fe830dbebeb544f80d982336de56c661c93c1e2b34a0e07`  
		Last Modified: Fri, 04 Dec 2026 04:10:10 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:6d388dc202bfa2a926bb236e4bd1e92a5848fc1eaf8723e114d61c316b617680
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **452.8 MB (452773781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8216e829dee8cec31ec3a2b5774f20537cc238d3544d7e6f185eb27efffe2383`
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
# Fri, 04 Dec 2026 04:09:36 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:09:36 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:09:36 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:09:36 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:09:36 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:09:36 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:09:36 GMT
ENV GRADLE_VERSION=9.9.3
# Fri, 04 Dec 2026 04:09:36 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Fri, 04 Dec 2026 04:09:40 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:09:40 GMT
USER gradle
# Fri, 04 Dec 2026 04:09:40 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:09:40 GMT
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
	-	`sha256:fa994551238d95fdea07dc262bd835ce64802e546931038602223f276cd66ca0`  
		Last Modified: Fri, 04 Dec 2026 04:10:14 GMT  
		Size: 95.4 MB (95390986 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:766f3dbbbe720aa810a92ecbafab4af0e8b2fc697944be3b9444edba95b2e7a0`  
		Last Modified: Fri, 04 Dec 2026 04:10:10 GMT  
		Size: 1.6 KB (1642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70fc2b00f01fbe7066b6d5db9e2ebab5f95b1b2b84d9ebd3359be7c472dfc6bf`  
		Last Modified: Fri, 04 Dec 2026 04:10:15 GMT  
		Size: 134.9 MB (134870628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a05032c32c0a519e3d7c4641fb417854c4f9147396f821554351cd177f9a5c42`  
		Last Modified: Fri, 04 Dec 2026 04:10:10 GMT  
		Size: 29.3 KB (29335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:cfe831af2e780bfb50c8691f2d8022a2a235db2750412cb72a3e9d7b687a450c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12692279 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c614e4e846559ee4423551890f53df3cc4c90b8ef1e23a7b84ad3d006834d63`

```dockerfile
```

-	Layers:
	-	`sha256:86b570061ac49f960c35459f141528512e0253088911b316afba509a58f6ce10`  
		Last Modified: Fri, 04 Dec 2026 04:10:11 GMT  
		Size: 12.7 MB (12670432 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c049a898f7a13a53041b62c9533a8da6fe1750dc2f142f4f671a1d02c91596de`  
		Last Modified: Fri, 04 Dec 2026 04:10:10 GMT  
		Size: 21.8 KB (21847 bytes)  
		MIME: application/vnd.in-toto+json
