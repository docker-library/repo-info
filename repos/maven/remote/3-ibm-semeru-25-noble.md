## `maven:3-ibm-semeru-25-noble`

```console
$ docker pull maven@sha256:95e00d63d90c84a80103fce3b2d3dee50b1f2894e26dc31fae32832b067e296e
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

### `maven:3-ibm-semeru-25-noble` - linux; amd64

```console
$ docker pull maven@sha256:cd455a0082cac470355f420bb9243b7e9e373440b00be4ba905f332274c6cb6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **333.7 MB (333715237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b33ea519bbd3fdc6c50a662e33d0fac4b71b784611cc5696d902c32e41471c7e`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:14:22 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:14:22 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:14:22 GMT
ENV JAVA_VERSION=25.0.5.0
# Wed, 02 Dec 2026 05:14:30 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='0d011789093c1e5e4da6843a8f40947a36c2f0af0199e6be64590d279e37e7cc';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_aarch64_linux_25.0.5.0.tar.gz';          ;;        amd64|x86_64)          ESUM='cb52686cd841bb76b55b66dabcbf890a303169158aa4bb10fa61040bf462f9b1';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_x64_linux_25.0.5.0.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='7aabbcc493502d4d0cad10b690a0f6fdd90f62e87c3df775440ee7e888694e38';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_ppc64le_linux_25.0.5.0.tar.gz';          ;;        s390x)          ESUM='d1b89a09ac193531eb5c558a20712477c85c933e6c3544c3545821a3114f7110';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_s390x_linux_25.0.5.0.tar.gz';          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 05:14:30 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:14:30 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Wed, 02 Dec 2026 05:15:33 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
# Wed, 02 Dec 2026 05:15:33 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:36:56 GMT
RUN apt-get update   && apt-get install -y git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:36:56 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:36:56 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:36:56 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:36:56 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:36:56 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:36:56 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:36:56 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:36:56 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:36:56 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:36:56 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:36:56 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:36:56 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:310713a1d8c57c50ba0f188dbf1a566dff7653596b125eefded056657418e27e`  
		Last Modified: Wed, 02 Dec 2026 05:15:54 GMT  
		Size: 15.2 MB (15196847 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13fac88ca337f99826101b650eadc22a6a5b77137983c647963018c876bdc138`  
		Last Modified: Wed, 02 Dec 2026 05:15:59 GMT  
		Size: 250.1 MB (250099792 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4176dc2e025e99d9725c93dddf3b5259ae5167b871c0a4b34b65ac239c5e1349`  
		Last Modified: Wed, 02 Dec 2026 05:15:54 GMT  
		Size: 6.7 MB (6687796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:159c97bc2d50d39a2b2a31fff704fcb361496173e83ee088e0acec6b11c8bf7a`  
		Last Modified: Wed, 02 Dec 2026 08:37:09 GMT  
		Size: 22.6 MB (22584702 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72e94eb4dd16b0fc7304b23e96475e075eee763ca87f0c370ac93387d29b270b`  
		Last Modified: Wed, 02 Dec 2026 08:37:09 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:867ccd8ab236beeaab2f7abd351c45abb53de14601ed5d0274e12476bf43d7cb`  
		Last Modified: Wed, 02 Dec 2026 08:37:09 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f56bb32ac11b457d2d282158d2fbfd84f0865d5cadd8cfdb028b253590a6a81c`  
		Last Modified: Wed, 02 Dec 2026 08:37:09 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibm-semeru-25-noble` - unknown; unknown

```console
$ docker pull maven@sha256:055d124047529442d04969435c4c7285949a4d5ccfbc22cc82f7452ffec5eb71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4791721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f9d167c33c21fc2d2b7153986f41aa61cd8a39ca350f7b5ad3bf99d32dcf2d1`

```dockerfile
```

-	Layers:
	-	`sha256:62734e88f9a936ba36acb15af1e7ad273ab0c9d9fe790f56c16d40ea3d910b71`  
		Last Modified: Wed, 02 Dec 2026 08:37:09 GMT  
		Size: 4.8 MB (4774857 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e3db5c17e121e83c34b2b58e6fe02a19c70b01e2f47eecbefa8b8df6018572d`  
		Last Modified: Wed, 02 Dec 2026 08:37:08 GMT  
		Size: 16.9 KB (16864 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-ibm-semeru-25-noble` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:2c9b07d41db83738df6c63fea5da5aa8fbf50813878acb61b0b0549a7601bbf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **328.6 MB (328638687 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecd9a4882ed33f5d31da36baa88116a99ad6ce558655879176a243d85a0d0b79`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:14:20 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:14:20 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:14:20 GMT
ENV JAVA_VERSION=25.0.5.0
# Wed, 02 Dec 2026 05:14:27 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='0d011789093c1e5e4da6843a8f40947a36c2f0af0199e6be64590d279e37e7cc';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_aarch64_linux_25.0.5.0.tar.gz';          ;;        amd64|x86_64)          ESUM='cb52686cd841bb76b55b66dabcbf890a303169158aa4bb10fa61040bf462f9b1';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_x64_linux_25.0.5.0.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='7aabbcc493502d4d0cad10b690a0f6fdd90f62e87c3df775440ee7e888694e38';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_ppc64le_linux_25.0.5.0.tar.gz';          ;;        s390x)          ESUM='d1b89a09ac193531eb5c558a20712477c85c933e6c3544c3545821a3114f7110';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_s390x_linux_25.0.5.0.tar.gz';          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 05:14:27 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:14:27 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Wed, 02 Dec 2026 05:15:30 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
# Wed, 02 Dec 2026 05:15:30 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:42:22 GMT
RUN apt-get update   && apt-get install -y git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:42:22 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:42:22 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:22 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:22 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:42:22 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:42:22 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:42:22 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:42:23 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:42:23 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:42:23 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:42:23 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:42:23 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d864e63d94dc44d628b28eafcc77f53684adc3f1c026a365791e5fc6408d59e`  
		Last Modified: Wed, 02 Dec 2026 05:15:51 GMT  
		Size: 15.1 MB (15081884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bec7b0632a998a804bff1e144c9c41d0d030247605be533aca7d2a3d269ac971`  
		Last Modified: Wed, 02 Dec 2026 05:15:56 GMT  
		Size: 246.1 MB (246073511 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718908d20548961218621764751b2cec3f263ea96814a7c44598931118513546`  
		Last Modified: Wed, 02 Dec 2026 05:15:51 GMT  
		Size: 6.5 MB (6516355 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d16c7915033858793754efc6a8984c81e37f4fd197064115a8b0cc5360eaf0db`  
		Last Modified: Wed, 02 Dec 2026 08:42:36 GMT  
		Size: 22.7 MB (22650280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5ca63f9a583185ed17bf9730e1a4c592dfde6c78fc733adb959f44e169b5ba2`  
		Last Modified: Wed, 02 Dec 2026 08:42:36 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:130b10a6b4e9ae07c5982ced1bd3af02dbd472e5f70259c1be17fa32432a27e3`  
		Last Modified: Wed, 02 Dec 2026 08:42:35 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e85dc1e2db7bd7f02dbacef15807726ab47703c6a894d04fa4791effb95ef047`  
		Last Modified: Wed, 02 Dec 2026 08:42:36 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibm-semeru-25-noble` - unknown; unknown

```console
$ docker pull maven@sha256:3b40fbad8e59c2555057a03afe8d7bd337597255c2fbd260e4f0a0c232f047ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4796461 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c89626ac42df55e3858ba68ec827e22bb6d256541cf30535a07bc5bd6fa4c1c`

```dockerfile
```

-	Layers:
	-	`sha256:5d5ee50cdf7251afa45b9b563f12a969e792fafd4da166877c5eb200de3b6b7f`  
		Last Modified: Wed, 02 Dec 2026 08:42:36 GMT  
		Size: 4.8 MB (4779463 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7ced92feb0e36f983a37703b449c4426cc5ffd027fb15122273a9b79c5252d56`  
		Last Modified: Wed, 02 Dec 2026 08:42:35 GMT  
		Size: 17.0 KB (16998 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-ibm-semeru-25-noble` - linux; ppc64le

```console
$ docker pull maven@sha256:905992861d7a6e04ecd38f12695adf548f1125dfb1b13add869d0fa66654460d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.9 MB (344935601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2496eaf6fdc00420c2772ad2600347e8e2400148c67e35c5c9a4a450937a815`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:20:58 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:20:58 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:20:58 GMT
ENV JAVA_VERSION=25.0.5.0
# Wed, 02 Dec 2026 05:33:40 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='0d011789093c1e5e4da6843a8f40947a36c2f0af0199e6be64590d279e37e7cc';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_aarch64_linux_25.0.5.0.tar.gz';          ;;        amd64|x86_64)          ESUM='cb52686cd841bb76b55b66dabcbf890a303169158aa4bb10fa61040bf462f9b1';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_x64_linux_25.0.5.0.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='7aabbcc493502d4d0cad10b690a0f6fdd90f62e87c3df775440ee7e888694e38';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_ppc64le_linux_25.0.5.0.tar.gz';          ;;        s390x)          ESUM='d1b89a09ac193531eb5c558a20712477c85c933e6c3544c3545821a3114f7110';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_s390x_linux_25.0.5.0.tar.gz';          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 05:33:40 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:33:40 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Wed, 02 Dec 2026 05:34:47 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
# Wed, 02 Dec 2026 05:34:47 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 12:22:46 GMT
RUN apt-get update   && apt-get install -y git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 12:22:46 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 12:22:46 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:22:46 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:22:46 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 12:22:46 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 12:22:46 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 12:22:47 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 12:22:47 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 12:22:47 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 12:22:47 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 12:22:47 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 12:22:47 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ee57fd054f33ea3a4f19e575df3755b9339ff33aaa00b9314600871da960b5e`  
		Last Modified: Wed, 02 Dec 2026 05:22:48 GMT  
		Size: 16.4 MB (16443160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac15b3f01035da5bfe4816da51b837898271252c28c621bc84cea23b5f2a82f5`  
		Last Modified: Wed, 02 Dec 2026 05:35:35 GMT  
		Size: 252.6 MB (252568209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6787ba431439e0e091376fa253ce96b93673e7bb7260c4dfde80c3d592e9b129`  
		Last Modified: Wed, 02 Dec 2026 05:35:29 GMT  
		Size: 5.5 MB (5527376 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28344918dbc1fe97583ba00ddc7bf6ed56e85a6382739d9faf57dc2d975988bd`  
		Last Modified: Wed, 02 Dec 2026 12:23:34 GMT  
		Size: 26.6 MB (26634795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d498273a283283ad2e482505cab34b64f547eb72fde152324768e4d3b98a5777`  
		Last Modified: Wed, 02 Dec 2026 12:23:33 GMT  
		Size: 9.4 MB (9351272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcad4e3d8046480c41e2b4277c80ffa77bd6ead02e51c21409e1f63fe6e92c8c`  
		Last Modified: Wed, 02 Dec 2026 12:23:33 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:352e12d24c9e5755e4d59b9ff7603d245f263abfdb1dcf38e17029d9ea3dc90b`  
		Last Modified: Wed, 02 Dec 2026 12:23:33 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibm-semeru-25-noble` - unknown; unknown

```console
$ docker pull maven@sha256:cbcc25f1d45f7b2289b647a3fd3951bebc0c62ec4d9d6adb748e316df811aabd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4786159 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a81b9c0a1bae6c862196093309fc706b44f7a9f80d9bf8759fb3429518739322`

```dockerfile
```

-	Layers:
	-	`sha256:7cc069cfc51d5ecaa781f93e62e3507b476006dffe740a056d847794a32bf27d`  
		Last Modified: Wed, 02 Dec 2026 12:23:33 GMT  
		Size: 4.8 MB (4769244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8d25b02fced8e08c23d43a9da79dd70d1fee8d598fa3492612be07cdc3782316`  
		Last Modified: Wed, 02 Dec 2026 12:23:33 GMT  
		Size: 16.9 KB (16915 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-ibm-semeru-25-noble` - linux; s390x

```console
$ docker pull maven@sha256:d1cc01ea4cf3a0e72b3d1bbd2a3c17ea504d0c1a0c8475d3f6c7b53e4dc1dd51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.2 MB (339181647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:191abe2b5c1df6fc2444c84dbe1e7155c1f679ee7097711d2d03a561e07783cf`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:25 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:25 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:25 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:26 GMT
ADD file:7f7afeaf9dcc91eb4ea279e527398d51b4ca403be49ee34714e4d5b3a2501b8e in / 
# Mon, 23 Nov 2026 10:51:26 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:11:18 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:11:18 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:11:18 GMT
ENV JAVA_VERSION=25.0.5.0
# Wed, 02 Dec 2026 05:13:16 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='0d011789093c1e5e4da6843a8f40947a36c2f0af0199e6be64590d279e37e7cc';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_aarch64_linux_25.0.5.0.tar.gz';          ;;        amd64|x86_64)          ESUM='cb52686cd841bb76b55b66dabcbf890a303169158aa4bb10fa61040bf462f9b1';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_x64_linux_25.0.5.0.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='7aabbcc493502d4d0cad10b690a0f6fdd90f62e87c3df775440ee7e888694e38';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_ppc64le_linux_25.0.5.0.tar.gz';          ;;        s390x)          ESUM='d1b89a09ac193531eb5c558a20712477c85c933e6c3544c3545821a3114f7110';          BINARY_URL='https://github.com/ibmruntimes/semeru25-binaries/releases/download/jdk-25.0.5.0/ibm-semeru-open-jdk_s390x_linux_25.0.5.0.tar.gz';          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 05:13:16 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:13:16 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Wed, 02 Dec 2026 05:14:19 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
# Wed, 02 Dec 2026 05:14:19 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 07:48:15 GMT
RUN apt-get update   && apt-get install -y git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:48:15 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 07:48:15 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 07:48:15 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 07:48:15 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 07:48:15 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 07:48:15 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 07:48:15 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 07:48:15 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 07:48:15 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 07:48:15 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 07:48:15 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 07:48:15 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:1a4b1bfe97fe99ce992fe834545cb274caa10d85cb337ad66064ba6ea85ea565`  
		Last Modified: Mon, 23 Nov 2026 11:44:04 GMT  
		Size: 30.0 MB (29969368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abebf8c3a3739b922c5221607f9f1eafffd71899b782e7ed989744a8631b894e`  
		Last Modified: Wed, 02 Dec 2026 05:12:52 GMT  
		Size: 15.2 MB (15191268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fc10c29c4cf2ffd8226a50f617fcbe3aa8e1c3a689e8f9301a27c44c11a392f`  
		Last Modified: Wed, 02 Dec 2026 05:14:49 GMT  
		Size: 254.0 MB (253969602 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18ff3587f81c13d93b2bf248e84665adb13d5cb150325f5d7ee0c9b368b169bf`  
		Last Modified: Wed, 02 Dec 2026 05:14:45 GMT  
		Size: 7.0 MB (6983032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b84b99bdb2f327ecae54f353bbce18876167a1deddfd6f75c1745ed907f09dd`  
		Last Modified: Wed, 02 Dec 2026 07:48:34 GMT  
		Size: 23.7 MB (23716099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5bf083031a026cc4e9534e5903ad0a73e91a308728c3a60a0814a2a6355632f`  
		Last Modified: Wed, 02 Dec 2026 07:48:34 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91b0312e31d448da78651bd05e1246a556b86ee945b19c143a8a06c22dd494e7`  
		Last Modified: Wed, 02 Dec 2026 07:48:33 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7def2b138e53c58895aacc5e91b1ce66fd9782d9c85ea45ad27f375a5082b844`  
		Last Modified: Wed, 02 Dec 2026 07:48:33 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-ibm-semeru-25-noble` - unknown; unknown

```console
$ docker pull maven@sha256:8bbf420ee1019bfa734e2969b80cdccca998bfa58e7210d9907efb796ee74829
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4780470 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62b6f46c68069856151715f29a7338d34ab9afa576c78fc8c7bc9376ea01d9be`

```dockerfile
```

-	Layers:
	-	`sha256:a19737e96a5d782738ba739ad21ede674f63b225de36798edaca018cc85bc4e4`  
		Last Modified: Wed, 02 Dec 2026 07:48:33 GMT  
		Size: 4.8 MB (4763608 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f68f08fedfeff6851c2acd05c50d072108d229df111488b470da4189664152f2`  
		Last Modified: Wed, 02 Dec 2026 07:48:33 GMT  
		Size: 16.9 KB (16862 bytes)  
		MIME: application/vnd.in-toto+json
