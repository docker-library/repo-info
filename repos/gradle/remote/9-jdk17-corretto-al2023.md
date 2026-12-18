## `gradle:9-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:067689782598377fe9621add6790fc460785bcbc9edcd7d7663aa43224e20794
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:871664282a89bfbcc4fffb7553eccef8bec6528868a986f0c8ff61ebc03c11f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **443.3 MB (443259163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d2ec3e01cd3926a21929685cb54555f33f99cf95972bb7adcbd547afd4b601e`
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
# Thu, 17 Dec 2026 22:33:51 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:33:51 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:33:51 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:33:51 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:33:51 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:33:51 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:33:51 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 17 Dec 2026 22:33:51 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 17 Dec 2026 22:33:54 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:33:54 GMT
USER gradle
# Thu, 17 Dec 2026 22:33:54 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:33:54 GMT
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
	-	`sha256:f792c8421363e09da6bcc82a46ef61422a6402d4220dee532dda1be9c34a7fe7`  
		Last Modified: Thu, 17 Dec 2026 22:34:47 GMT  
		Size: 96.2 MB (96182231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2d526b35d21229ba50799a66133dff50a3bbc6d90ede1b6d6240ef25d6ebd33`  
		Last Modified: Thu, 17 Dec 2026 22:34:43 GMT  
		Size: 1.6 KB (1650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd079a05e6ab5eda7f3b054002c6e5ad37990dafda3417ea867ae212fbe76c2`  
		Last Modified: Thu, 17 Dec 2026 22:34:48 GMT  
		Size: 135.0 MB (134971311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdecab8e4889f21d536417e497c2b8b7e08e515f58e6af3e92f7b5267701e7b8`  
		Last Modified: Thu, 17 Dec 2026 22:34:43 GMT  
		Size: 25.6 KB (25609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:ace19d54339526fb022fa38db709a02c0f54749ae3445e35813bf2495fc5106e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13087003 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2dad0408d009859eb4b62b7986cc94c19091ef1d1eac397fcaa1f288e1dc17b`

```dockerfile
```

-	Layers:
	-	`sha256:98e678af6b8a36a4966d6f11cca2504af974ec9ac6400a29c1d21efe5199a58c`  
		Last Modified: Thu, 17 Dec 2026 22:34:44 GMT  
		Size: 13.1 MB (13065508 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03ccb1abcc35f0e42df9439275e3ebed5669b3b27c7598aab5495c00b7915a32`  
		Last Modified: Thu, 17 Dec 2026 22:34:43 GMT  
		Size: 21.5 KB (21495 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:628837c66328b5f5df3be4d1437003c97e97a631a56b53395963de18ba84cf2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **440.4 MB (440368246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c202cde7e97e841a5ff78893e6363db4ba04977904ded8950e532a50a4de1f0`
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
# Thu, 17 Dec 2026 22:33:42 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:33:42 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:33:42 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:33:42 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:33:42 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:33:42 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:33:42 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 17 Dec 2026 22:33:42 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 17 Dec 2026 22:33:45 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:33:45 GMT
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
	-	`sha256:11c8c0fbd782ba75f77c9cfc8a234c50763d218ea8390a1f7bb23700a1e9429d`  
		Last Modified: Thu, 17 Dec 2026 22:12:24 GMT  
		Size: 156.3 MB (156292810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c02afc2ef885a9f35b011190bcdd789f00a4f6c5c688b6afee32ae334c2c2d6`  
		Last Modified: Thu, 17 Dec 2026 22:34:40 GMT  
		Size: 95.6 MB (95561940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:199a3bf11690e346c92346f5fa2169265ed69f0f40acf04007f83c992e2fcd6b`  
		Last Modified: Thu, 17 Dec 2026 22:34:36 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa05943283088c7c56023fea6d9780d0d01da5f82c3ce6379c83c0aeb6119f3e`  
		Last Modified: Thu, 17 Dec 2026 22:34:41 GMT  
		Size: 135.0 MB (134971312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d80a69545b0ec636031dc0667c0266756a0865bc4e51fdbbb20b4cce2d8186d3`  
		Last Modified: Thu, 17 Dec 2026 22:34:36 GMT  
		Size: 29.3 KB (29332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:27156482e7cc7b48761e276547101345348415ba80510eda36139d15a6bec112
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13086202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c2c64ec115e8f5e39773b53410bdfe5c017d3a7d29758f07f72fd771a3b7f23`

```dockerfile
```

-	Layers:
	-	`sha256:50dcb8340652e5ae2b0a705b8a78027db7a90fc3e773168422baa25cfb1dca9a`  
		Last Modified: Thu, 17 Dec 2026 22:34:37 GMT  
		Size: 13.1 MB (13064508 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:071b78c4790fc6947c0a758201de763b84f689dc4bb3e0218c3d4f4495e81345`  
		Last Modified: Thu, 17 Dec 2026 22:34:36 GMT  
		Size: 21.7 KB (21694 bytes)  
		MIME: application/vnd.in-toto+json
