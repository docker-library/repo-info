## `ibm-semeru-runtimes:open-jdk-25.0.5.10-jre-noble`

```console
$ docker pull ibm-semeru-runtimes@sha256:7104c67beba270953dc7ad5ff264876cc758f39e31d19a3e0d3551e62723905e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `ibm-semeru-runtimes:open-jdk-25.0.5.10-jre-noble` - linux; amd64

```console
$ docker pull ibm-semeru-runtimes@sha256:67ac98aa28d472c471589daac32345cd7ef4cff20f43f6c030dd5604d125b5c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.8 MB (108828886 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b08f8b8f7ab66c4a5426f3d90776b90598dd3db4fc007f488c4599f45af0b824`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 01:14:29 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 22 Dec 2026 01:14:29 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:14:29 GMT
ENV JAVA_VERSION=25.0.5.10
# Tue, 22 Dec 2026 01:14:32 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='767a17d108914accd45cadfaa13cbf5bbaf93a79c9074efb027c519c7cf0d26a';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_aarch64_linux_25.0.5.10.tar.gz';          ;;        amd64|x86_64)          ESUM='5c06c072ca8cdc48b85e16b65a10a9e33c2ab4a1769b1c63e9cfa9e11bee49e4';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_x64_linux_25.0.5.10.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='b00586fa13e6cae48a83733db26a83f3997d3ab8fa0d3d5d598b7db32b0c1c1e';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_ppc64le_linux_25.0.5.10.tar.gz';          ;;        s390x)          ESUM='6ca85855bebedf0f5b6f9f62b1c2e44ea45008605bfa5687207ad7c6b5b40429';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_s390x_linux_25.0.5.10.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Tue, 22 Dec 2026 01:14:32 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 01:14:32 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Tue, 22 Dec 2026 01:15:35 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
# Tue, 22 Dec 2026 01:15:35 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e8fcddfb554a5c98b262a4341c4a758c7e5fe0fbe39dc997081b7733d890e02`  
		Last Modified: Tue, 22 Dec 2026 01:16:13 GMT  
		Size: 12.8 MB (12787692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:646ab3cdc180c4a0a9c680ba1fe44bcc8be2bc01457b1215ecb82a75d9b47ffa`  
		Last Modified: Tue, 22 Dec 2026 01:16:14 GMT  
		Size: 60.8 MB (60794239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cd000ae903e135faeef85708410bcda09e5d11e7264ef364072315ef0b5041e`  
		Last Modified: Tue, 22 Dec 2026 01:16:13 GMT  
		Size: 5.5 MB (5451130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibm-semeru-runtimes:open-jdk-25.0.5.10-jre-noble` - unknown; unknown

```console
$ docker pull ibm-semeru-runtimes@sha256:3bc8775ac0c44742a09aa33e8e0708e9dd94e01603e3e4c00d3ea68c7c5554af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3200907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf0da9d791200b6f877af4ea9139efd3c91018f1bd285f5255a119edf4f06d12`

```dockerfile
```

-	Layers:
	-	`sha256:d355dfb98a9f0cd0de4e7313730f82bc46bea7b57be91e22fe1ae0e3b8d68518`  
		Last Modified: Tue, 22 Dec 2026 01:16:12 GMT  
		Size: 3.2 MB (3175686 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08a122a8a4514d154edae57e56e4bb689d2bf52d1c473b83df17d3f7f96b75b5`  
		Last Modified: Tue, 22 Dec 2026 01:16:12 GMT  
		Size: 25.2 KB (25221 bytes)  
		MIME: application/vnd.in-toto+json

### `ibm-semeru-runtimes:open-jdk-25.0.5.10-jre-noble` - linux; arm64 variant v8

```console
$ docker pull ibm-semeru-runtimes@sha256:2c38c3fe947e3176542816e2dd79ea5703fcf4d19ecce10430b02b787772a5e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.0 MB (105995214 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5604e56dbb8ed82fd73a6c9d55866c0bb8b20240ceb86ecd16563c72b35b0a9c`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 01:13:25 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 22 Dec 2026 01:13:25 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:13:25 GMT
ENV JAVA_VERSION=25.0.5.10
# Tue, 22 Dec 2026 01:15:40 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='767a17d108914accd45cadfaa13cbf5bbaf93a79c9074efb027c519c7cf0d26a';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_aarch64_linux_25.0.5.10.tar.gz';          ;;        amd64|x86_64)          ESUM='5c06c072ca8cdc48b85e16b65a10a9e33c2ab4a1769b1c63e9cfa9e11bee49e4';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_x64_linux_25.0.5.10.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='b00586fa13e6cae48a83733db26a83f3997d3ab8fa0d3d5d598b7db32b0c1c1e';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_ppc64le_linux_25.0.5.10.tar.gz';          ;;        s390x)          ESUM='6ca85855bebedf0f5b6f9f62b1c2e44ea45008605bfa5687207ad7c6b5b40429';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_s390x_linux_25.0.5.10.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Tue, 22 Dec 2026 01:15:40 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 01:15:40 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Tue, 22 Dec 2026 01:16:44 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
# Tue, 22 Dec 2026 01:16:44 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfc76a3710b115079edc91699c1b7c3437ac28971acdfeab868b1e9c5d411fa8`  
		Last Modified: Tue, 22 Dec 2026 01:15:24 GMT  
		Size: 12.8 MB (12824885 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99a7abcb6f07db67aadabc2b81048a144e911bbfa86f2ed4462dba3baf7c148b`  
		Last Modified: Tue, 22 Dec 2026 01:17:29 GMT  
		Size: 58.9 MB (58937807 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d758322aae2e464ceab5040a73cb96a8e8b1777101f05e01523a9f20af3d4a82`  
		Last Modified: Tue, 22 Dec 2026 01:17:28 GMT  
		Size: 5.3 MB (5264806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibm-semeru-runtimes:open-jdk-25.0.5.10-jre-noble` - unknown; unknown

```console
$ docker pull ibm-semeru-runtimes@sha256:1e089075acff93edc2b8e0d3fa7df639d6f1baab0511921fe178db0feac52e51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3199559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0143bfe4c8403393666c4d2f99fd1dd51a1fe09e4a5d29c49399b92e3982abf`

```dockerfile
```

-	Layers:
	-	`sha256:112917b5157d7d7388717c4f90beca463e958c0649ca141ef4a3ec4696333ef0`  
		Last Modified: Tue, 22 Dec 2026 01:17:28 GMT  
		Size: 3.2 MB (3174228 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91d4f0ef6b4d7a5c4b27433bb32852be9f8ca8744332543cfb85eba6205dd8c8`  
		Last Modified: Tue, 22 Dec 2026 01:17:28 GMT  
		Size: 25.3 KB (25331 bytes)  
		MIME: application/vnd.in-toto+json

### `ibm-semeru-runtimes:open-jdk-25.0.5.10-jre-noble` - linux; ppc64le

```console
$ docker pull ibm-semeru-runtimes@sha256:767a8ff07c4d3403508a4e74301c22d8f425800156acc86caf64de055e1be464
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.8 MB (114819227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79409c039680b34e4b197cb630c77a276e25d7ad3802f716878be3db3f659dc6`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 04:02:39 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 22 Dec 2026 04:02:39 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 04:02:39 GMT
ENV JAVA_VERSION=25.0.5.10
# Tue, 22 Dec 2026 04:56:23 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='767a17d108914accd45cadfaa13cbf5bbaf93a79c9074efb027c519c7cf0d26a';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_aarch64_linux_25.0.5.10.tar.gz';          ;;        amd64|x86_64)          ESUM='5c06c072ca8cdc48b85e16b65a10a9e33c2ab4a1769b1c63e9cfa9e11bee49e4';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_x64_linux_25.0.5.10.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='b00586fa13e6cae48a83733db26a83f3997d3ab8fa0d3d5d598b7db32b0c1c1e';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_ppc64le_linux_25.0.5.10.tar.gz';          ;;        s390x)          ESUM='6ca85855bebedf0f5b6f9f62b1c2e44ea45008605bfa5687207ad7c6b5b40429';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_s390x_linux_25.0.5.10.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Tue, 22 Dec 2026 04:56:23 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 04:56:23 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Tue, 22 Dec 2026 04:57:29 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
# Tue, 22 Dec 2026 04:57:29 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e474b5dd4965daf1e4eac4318c7685d4e3f1813aa81ef26ecf96f3a7852f481f`  
		Last Modified: Tue, 22 Dec 2026 04:05:28 GMT  
		Size: 13.8 MB (13751041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65d96c4be1e02cc04570343260c4b52572f05fae6aeda1ca5d07082c6e38889f`  
		Last Modified: Tue, 22 Dec 2026 04:58:31 GMT  
		Size: 62.3 MB (62328462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6ef210ba1c2771a42f6cfe85b746933d04aed1dbf63a3c562c2d2fa1c342472`  
		Last Modified: Tue, 22 Dec 2026 04:58:30 GMT  
		Size: 4.3 MB (4328951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibm-semeru-runtimes:open-jdk-25.0.5.10-jre-noble` - unknown; unknown

```console
$ docker pull ibm-semeru-runtimes@sha256:2472403a51c9245668f450ebb282ed8795889a47b8ea564e0a6b94dce992d5bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3205570 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49266e565243d2405f902251d147871150a2980e7abf9bb2e95cc3f59b58e43a`

```dockerfile
```

-	Layers:
	-	`sha256:c25cf0988f4bc76ad559aa115b0c3d5d01fd9cecce6f96b1d41af5b5dca16724`  
		Last Modified: Tue, 22 Dec 2026 04:58:30 GMT  
		Size: 3.2 MB (3180314 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9c643a3cc01dbb550e37fe62e6e245475d2b842a8235f726c8f662a4c12769bf`  
		Last Modified: Tue, 22 Dec 2026 04:58:29 GMT  
		Size: 25.3 KB (25256 bytes)  
		MIME: application/vnd.in-toto+json

### `ibm-semeru-runtimes:open-jdk-25.0.5.10-jre-noble` - linux; s390x

```console
$ docker pull ibm-semeru-runtimes@sha256:22fd6c0cc9a042a964e874e0a22f0b3435c57539110e1db667207a437e115b4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.8 MB (111834511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:697ddb561ca7a0e0c8a994390be3e5414d654a8f10d9c52e84450910e498a814`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:07 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:07 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:07 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:09 GMT
ADD file:4198cadc0aa3ea3f6da34cb1919b5e5f3aaf6227c882e1d1e3f2bf15c2072b2c in / 
# Mon, 14 Dec 2026 21:29:09 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:09:38 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:09:38 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:09:38 GMT
ENV JAVA_VERSION=25.0.5.10
# Tue, 22 Dec 2026 01:57:34 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='767a17d108914accd45cadfaa13cbf5bbaf93a79c9074efb027c519c7cf0d26a';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_aarch64_linux_25.0.5.10.tar.gz';          ;;        amd64|x86_64)          ESUM='5c06c072ca8cdc48b85e16b65a10a9e33c2ab4a1769b1c63e9cfa9e11bee49e4';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_x64_linux_25.0.5.10.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='b00586fa13e6cae48a83733db26a83f3997d3ab8fa0d3d5d598b7db32b0c1c1e';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_ppc64le_linux_25.0.5.10.tar.gz';          ;;        s390x)          ESUM='6ca85855bebedf0f5b6f9f62b1c2e44ea45008605bfa5687207ad7c6b5b40429';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.10/ibm-semeru-open-jre_s390x_linux_25.0.5.10.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Tue, 22 Dec 2026 01:57:34 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 01:57:34 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Tue, 22 Dec 2026 01:58:38 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
# Tue, 22 Dec 2026 01:58:38 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:1e5924416e3d6418aa61b94586232b9243ecd0ea7be131e393a40da32712ed66`  
		Last Modified: Mon, 14 Dec 2026 22:16:31 GMT  
		Size: 30.0 MB (29977171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeab797650d8234b37937d98e64e634909ec650c73bc1b99a38be7893c4b2d34`  
		Last Modified: Wed, 16 Dec 2026 04:11:28 GMT  
		Size: 13.1 MB (13098940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c653a2f753ad579c902353499f8eb19882136e676505a86af607d09e5166900`  
		Last Modified: Tue, 22 Dec 2026 01:59:25 GMT  
		Size: 63.0 MB (63020858 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dc3e2876444737db14234862d88f7289960dd4c38ae54c856b42228c49a7e28`  
		Last Modified: Tue, 22 Dec 2026 01:59:24 GMT  
		Size: 5.7 MB (5737542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibm-semeru-runtimes:open-jdk-25.0.5.10-jre-noble` - unknown; unknown

```console
$ docker pull ibm-semeru-runtimes@sha256:e59afe7484b43a6f5738d2ce4cdee5ec692825e5cd31c135daecf49bf7ab986e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3203105 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2cd0eccb0434fdb68e91322fc4a1b8e5b3ef31066cd839b99076ee951fd2dddd`

```dockerfile
```

-	Layers:
	-	`sha256:548fe1529e20810c13e07cc339562697cf28db80a09fbcbc91c395c1b25d823f`  
		Last Modified: Tue, 22 Dec 2026 01:59:24 GMT  
		Size: 3.2 MB (3177884 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e98aac1f105a6c43c8241cd73b60457aeb1d76fd37b5de7b365f4934c7a0c5e4`  
		Last Modified: Tue, 22 Dec 2026 01:59:24 GMT  
		Size: 25.2 KB (25221 bytes)  
		MIME: application/vnd.in-toto+json
