## `gradle:8-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:287e4367b2414510055032246aab1d7c19109e5587cf51ec18226a3a17985e5e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:8faddee1fc40cb321afd4f090e82166c71ac4661fab3e54310bcf29333ce0f34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **445.2 MB (445229802 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a93f979f263373191bad0dc40910665bf46cc59c176925ae5ba900a05edf4b21`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:33 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:33 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:33 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:33 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:33 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 17 Dec 2026 22:34:02 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:34:02 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:34:02 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:34:03 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:34:03 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:34:03 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:34:03 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 17 Dec 2026 22:34:03 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 17 Dec 2026 22:34:06 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:34:06 GMT
USER gradle
# Thu, 17 Dec 2026 22:34:06 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:34:06 GMT
USER root
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed27fbbad9e79284561195f9d13912b719c35788be6dc7215f0b9bf8a676131`  
		Last Modified: Thu, 17 Dec 2026 22:12:16 GMT  
		Size: 157.4 MB (157430146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a73acdb3b9022ec93d6f9ce0f8687eb28672b6c8517e18273761875c4295e9d3`  
		Last Modified: Thu, 17 Dec 2026 22:35:00 GMT  
		Size: 96.2 MB (96182166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb5fef1acedbcffa84af38f8718809722160fb937a554cc1588faddcef5679cd`  
		Last Modified: Thu, 17 Dec 2026 22:34:55 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2667366ce1b1541bcc7683862272eee6ea11fed539da64c487796f0e9e2672af`  
		Last Modified: Thu, 17 Dec 2026 22:35:00 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7ca7f7c53242904e15a570c20a878fc5bd75177983268e50403fbe1f34fc78f`  
		Last Modified: Thu, 17 Dec 2026 22:34:56 GMT  
		Size: 54.9 KB (54897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:689576ecf29288d3d727441ace48bacef9e1d186864908904e695bb012260554
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12920251 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e34f13c6f058dd7cd06dcc4bbf11bca8c966f871488590d7fb42e0f8d5654d03`

```dockerfile
```

-	Layers:
	-	`sha256:bb21af5409dc6bc67724ce1f1657e40d82cc78414f5e8627451c797890855d5f`  
		Last Modified: Thu, 17 Dec 2026 22:34:56 GMT  
		Size: 12.9 MB (12899386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:520b575663b94634cc032372f796c759b3bd3140dcf1ad22418dc12d63dcb5dd`  
		Last Modified: Thu, 17 Dec 2026 22:34:56 GMT  
		Size: 20.9 KB (20865 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:2b049297d40dd70f5e245c1971406a178c529cf613c57eb33aaaf0ecc9ac4a8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **442.3 MB (442338498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93c2d8a80a7569cdf4b7e23c04f32291351210ea330646647b959bb40e994d1d`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:39 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:39 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:39 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:39 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:39 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 17 Dec 2026 22:34:03 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:34:03 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:34:03 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:34:03 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:34:03 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:34:03 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:34:03 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 17 Dec 2026 22:34:03 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 17 Dec 2026 22:34:06 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:34:06 GMT
USER gradle
# Thu, 17 Dec 2026 22:34:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:34:07 GMT
USER root
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11c8c0fbd782ba75f77c9cfc8a234c50763d218ea8390a1f7bb23700a1e9429d`  
		Last Modified: Thu, 17 Dec 2026 22:12:24 GMT  
		Size: 156.3 MB (156292810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:208449edbb5547c51a07e01a7913609cded33b1fb775de878e44d6f25784eea3`  
		Last Modified: Thu, 17 Dec 2026 22:35:05 GMT  
		Size: 95.6 MB (95560580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb5fef1acedbcffa84af38f8718809722160fb937a554cc1588faddcef5679cd`  
		Last Modified: Thu, 17 Dec 2026 22:34:55 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa12d21ffee5642ad03068586be11373cf3a1304e046b1200d7019a6e74e76e5`  
		Last Modified: Thu, 17 Dec 2026 22:35:06 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4177c83711b08bae9ffa961f2d2767af4b4ddbe1aefcaeada61f025fb87db69c`  
		Last Modified: Thu, 17 Dec 2026 22:35:01 GMT  
		Size: 59.5 KB (59526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:f4b2e712c26ecd7490f8731b9b9528bf44ca0540ff3d06c37c57d25144e871a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12919400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e36a26e5d6f485495b5dc3ff146dcb51ca3f23a30b4f60b42ceb39925be449f4`

```dockerfile
```

-	Layers:
	-	`sha256:ca6509a7866ff6c29d453764bd133a4735278c7a30f29ebcde176a28e8436089`  
		Last Modified: Thu, 17 Dec 2026 22:35:01 GMT  
		Size: 12.9 MB (12898362 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21c8912ff67e88892c96e0a92198c256d8bff07a008b816fe550c2d7df8a34da`  
		Last Modified: Thu, 17 Dec 2026 22:35:01 GMT  
		Size: 21.0 KB (21038 bytes)  
		MIME: application/vnd.in-toto+json
