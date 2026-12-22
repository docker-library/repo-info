## `ibm-semeru-runtimes:open-17.0.21.10-jdk-resolute`

```console
$ docker pull ibm-semeru-runtimes@sha256:9f0e5acf111c29843c68a099e59f9a98f231f0e5cf5c708326ea3d74e8180134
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

### `ibm-semeru-runtimes:open-17.0.21.10-jdk-resolute` - linux; amd64

```console
$ docker pull ibm-semeru-runtimes@sha256:50ba9200c45767b39829178a8604efede134981620760eb159c2966342d07fb3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.1 MB (302056657 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa87b11bb7b3677de570a4f455fc71270e18fc489a9eb335e0126cdb9612965c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Tue, 22 Dec 2026 01:11:46 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 22 Dec 2026 01:11:46 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:11:46 GMT
ENV JAVA_VERSION=17.0.21.10
# Tue, 22 Dec 2026 01:12:01 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='7209b76f2b4618f5e863d6613f86df3ab2ab92f5328367774c4731bcf9e142ff';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_aarch64_linux_17.0.21.10.tar.gz';          ;;        amd64|x86_64)          ESUM='c167fed5ae7b3c1011a73e394d0c83f2148df3237d550d48f43ef2e767bc5714';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_x64_linux_17.0.21.10.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='5f8e8ebf577450e5f6f6f5768087c70bd962470ebf80ed8bf7c82528aac33706';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_ppc64le_linux_17.0.21.10.tar.gz';          ;;        s390x)          ESUM='f69a9cac2ce68b91806130886c8799724265176c765eb4f2b26be4ca5c705945';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_s390x_linux_17.0.21.10.tar.gz';          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Tue, 22 Dec 2026 01:12:01 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 01:12:01 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Tue, 22 Dec 2026 01:13:04 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95cd1fe5578218a0b0af3d2df736215888916d84acd498ac899cf6fe70ba783e`  
		Last Modified: Tue, 22 Dec 2026 01:13:53 GMT  
		Size: 25.1 MB (25148583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d72622f13e7ab6118322504a043bd727b42d5c92a0d06d6c358225c67b39ac53`  
		Last Modified: Tue, 22 Dec 2026 01:13:57 GMT  
		Size: 228.5 MB (228505830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:879b1d76f48cb4194d1ab6a00221bc6f79f5e338b325244bc76c9e6cb8edd41e`  
		Last Modified: Tue, 22 Dec 2026 01:13:52 GMT  
		Size: 6.2 MB (6234431 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibm-semeru-runtimes:open-17.0.21.10-jdk-resolute` - unknown; unknown

```console
$ docker pull ibm-semeru-runtimes@sha256:4587a2d0488bea700182395c0bdfbba18ac508eabad56226e44e3aef80bf21d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5286679 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87ebe52f7ded4412427ea669e3f12b5d2e30504561faf3f32b062f207142af37`

```dockerfile
```

-	Layers:
	-	`sha256:e0b65b88c119e92f8a843738959fd62e9d3efe279af51383d62d15b1afb4dc0a`  
		Last Modified: Tue, 22 Dec 2026 01:13:52 GMT  
		Size: 5.3 MB (5260157 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1992d53884232ee22fedcc947e53ec5d2f78232028992d5487d667cf791bbab2`  
		Last Modified: Tue, 22 Dec 2026 01:13:52 GMT  
		Size: 26.5 KB (26522 bytes)  
		MIME: application/vnd.in-toto+json

### `ibm-semeru-runtimes:open-17.0.21.10-jdk-resolute` - linux; arm64 variant v8

```console
$ docker pull ibm-semeru-runtimes@sha256:de811fd12c4a576da7590d32dd3334fd2b90a63238fe7523ad2cb2b4bf83ed03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.9 MB (296948381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a264c954e8003fdee15f6c752fc31e387e92e4d2420cca792acfead3715e7353`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Tue, 22 Dec 2026 01:12:43 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 22 Dec 2026 01:12:43 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:12:43 GMT
ENV JAVA_VERSION=17.0.21.10
# Tue, 22 Dec 2026 01:12:49 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='7209b76f2b4618f5e863d6613f86df3ab2ab92f5328367774c4731bcf9e142ff';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_aarch64_linux_17.0.21.10.tar.gz';          ;;        amd64|x86_64)          ESUM='c167fed5ae7b3c1011a73e394d0c83f2148df3237d550d48f43ef2e767bc5714';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_x64_linux_17.0.21.10.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='5f8e8ebf577450e5f6f6f5768087c70bd962470ebf80ed8bf7c82528aac33706';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_ppc64le_linux_17.0.21.10.tar.gz';          ;;        s390x)          ESUM='f69a9cac2ce68b91806130886c8799724265176c765eb4f2b26be4ca5c705945';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_s390x_linux_17.0.21.10.tar.gz';          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Tue, 22 Dec 2026 01:12:49 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 01:12:49 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Tue, 22 Dec 2026 01:13:52 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d57259c6a5f76c3d7c4f2eb62c8dde253ed96a8c866445fa44b95515694617b2`  
		Last Modified: Tue, 22 Dec 2026 01:14:41 GMT  
		Size: 25.2 MB (25202367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3c2b02c00e7934bb8939e4708042b003ccdaa9ace03eeef7a648fa7d2b69d4c`  
		Last Modified: Tue, 22 Dec 2026 01:14:46 GMT  
		Size: 224.6 MB (224582320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e03b8dd93c9bc66f834acc5154f1fa5d00a4886ede7c8af486dd7eeeaaf43ef5`  
		Last Modified: Tue, 22 Dec 2026 01:14:41 GMT  
		Size: 6.0 MB (6016130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibm-semeru-runtimes:open-17.0.21.10-jdk-resolute` - unknown; unknown

```console
$ docker pull ibm-semeru-runtimes@sha256:37ef089f57007cf772436b910615f4d4c6f6e546cc24c0c4affb1a55e0bf8934
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5284577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6491b88f7e347e3dbb4aaf473f5901a43cd3b4b338508bacc13443eaa23710e`

```dockerfile
```

-	Layers:
	-	`sha256:bb6080e7e002c25a5ff34207a43a1e5672df6ae9498b69e17d9ac88317a65726`  
		Last Modified: Tue, 22 Dec 2026 01:14:41 GMT  
		Size: 5.3 MB (5257919 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:61d1d39e39a43782c9a9bfacdc65bad52b8c8be96fa847fccd0212657dc4a8f1`  
		Last Modified: Tue, 22 Dec 2026 01:14:40 GMT  
		Size: 26.7 KB (26658 bytes)  
		MIME: application/vnd.in-toto+json

### `ibm-semeru-runtimes:open-17.0.21.10-jdk-resolute` - linux; ppc64le

```console
$ docker pull ibm-semeru-runtimes@sha256:57d1a774bd88a88e8d5f465a5aa0036756a855f5f76cde11b350d8bcea198e76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.6 MB (312623150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62336805af015b0d7ff556a18467f2a5570967c8e74346f7ee650d41252b1819`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:52:59 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8875.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:00.878651+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:00.878651+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:01 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8875.tar
# Tue, 22 Dec 2026 04:04:43 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 22 Dec 2026 04:04:43 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 04:04:43 GMT
ENV JAVA_VERSION=17.0.21.10
# Tue, 22 Dec 2026 04:19:53 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='7209b76f2b4618f5e863d6613f86df3ab2ab92f5328367774c4731bcf9e142ff';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_aarch64_linux_17.0.21.10.tar.gz';          ;;        amd64|x86_64)          ESUM='c167fed5ae7b3c1011a73e394d0c83f2148df3237d550d48f43ef2e767bc5714';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_x64_linux_17.0.21.10.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='5f8e8ebf577450e5f6f6f5768087c70bd962470ebf80ed8bf7c82528aac33706';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_ppc64le_linux_17.0.21.10.tar.gz';          ;;        s390x)          ESUM='f69a9cac2ce68b91806130886c8799724265176c765eb4f2b26be4ca5c705945';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_s390x_linux_17.0.21.10.tar.gz';          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Tue, 22 Dec 2026 04:19:53 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 04:19:53 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Tue, 22 Dec 2026 04:20:58 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
```

-	Layers:
	-	`sha256:b5aa7674d6c8e3b33ad5e61a4cb16513b3ed8bd500bafa8f7b9d2d507ecf3e72`  
		Last Modified: Mon, 23 Nov 2026 20:06:13 GMT  
		Size: 47.3 MB (47288186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed038ec249c9c33544e354b0b7ac6dd7ebe8253881f584449a78b685ff4fff82`  
		Last Modified: Mon, 23 Nov 2026 20:06:16 GMT  
		Size: 392.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df11814ecb308bba46265ec6f461349690f5dd152cef147b5f53a44375b5d78f`  
		Last Modified: Tue, 22 Dec 2026 04:07:37 GMT  
		Size: 27.6 MB (27623393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da5c369890d6f073a5d01f68d2348ea1df2f0eaccf06c6d4e6ee9295a25f196a`  
		Last Modified: Tue, 22 Dec 2026 04:22:50 GMT  
		Size: 232.6 MB (232576473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e615ccd1a441ff4460b77b1ede4d103ff35950d753a032d7499ba768d55c19ce`  
		Last Modified: Tue, 22 Dec 2026 04:22:46 GMT  
		Size: 5.1 MB (5134706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibm-semeru-runtimes:open-17.0.21.10-jdk-resolute` - unknown; unknown

```console
$ docker pull ibm-semeru-runtimes@sha256:5de9ae369f806523cee3775ae0cd5c661be832cf32e4048b7d3688861ec30ee2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5290539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a632c395bb2b0539eeb57fcd0097a32cef466e7323027c070ea077c2f196d3d`

```dockerfile
```

-	Layers:
	-	`sha256:bda4fffcb10c2dd8ad25320915bfc752ff90c67da9daf220a77d7cb4752d68df`  
		Last Modified: Tue, 22 Dec 2026 04:22:45 GMT  
		Size: 5.3 MB (5263969 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9710093b96d6c9f55f1b89496e877462c0339050de8bd0afa69b9c25f297617c`  
		Last Modified: Tue, 22 Dec 2026 04:22:45 GMT  
		Size: 26.6 KB (26570 bytes)  
		MIME: application/vnd.in-toto+json

### `ibm-semeru-runtimes:open-17.0.21.10-jdk-resolute` - linux; s390x

```console
$ docker pull ibm-semeru-runtimes@sha256:a78553bb75f793e1468f1918b6cee42ec870c6ee702bf8ab73c6f91db1ff4e57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **305.2 MB (305234855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a92f6d4a36e4545549b9cdf1c6c21391c3ab06d00798ea61d093016da3df2f0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8912.tar --tag 26.04
# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:50:38.973915+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:50:38.973915+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8912.tar
# Tue, 22 Dec 2026 01:48:10 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 22 Dec 2026 01:48:10 GMT
RUN apt-get update     && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata curl ca-certificates fontconfig locales     && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen     && locale-gen en_US.UTF-8     && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:48:10 GMT
ENV JAVA_VERSION=17.0.21.10
# Tue, 22 Dec 2026 02:26:14 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          ESUM='7209b76f2b4618f5e863d6613f86df3ab2ab92f5328367774c4731bcf9e142ff';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_aarch64_linux_17.0.21.10.tar.gz';          ;;        amd64|x86_64)          ESUM='c167fed5ae7b3c1011a73e394d0c83f2148df3237d550d48f43ef2e767bc5714';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_x64_linux_17.0.21.10.tar.gz';          ;;        ppc64el|ppc64le)          ESUM='5f8e8ebf577450e5f6f6f5768087c70bd962470ebf80ed8bf7c82528aac33706';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_ppc64le_linux_17.0.21.10.tar.gz';          ;;        s390x)          ESUM='f69a9cac2ce68b91806130886c8799724265176c765eb4f2b26be4ca5c705945';          BINARY_URL='https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.21.10/ibm-semeru-open-jdk_s390x_linux_17.0.21.10.tar.gz';          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /tmp/openjdk.tar.gz ${BINARY_URL};     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p /opt/java/openjdk;     cd /opt/java/openjdk;     tar -xf /tmp/openjdk.tar.gz --strip-components=1;     rm -rf /tmp/openjdk.tar.gz; # buildkit
# Tue, 22 Dec 2026 02:26:14 GMT
ENV JAVA_HOME=/opt/java/openjdk PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 02:26:14 GMT
ENV JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:+PortableSharedCache -XX:+IdleTuningGcOnIdle -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,readonly,nonFatal
# Tue, 22 Dec 2026 02:27:18 GMT
RUN set -eux;     unset OPENJ9_JAVA_OPTIONS;     SCC_SIZE="50m";     DOWNLOAD_PATH_TOMCAT=/tmp/tomcat;     INSTALL_PATH_TOMCAT=/opt/tomcat-home;     export CATALINA_PID=/opt/tomcat-home/tomcat.pid;     TOMCAT_CHECKSUM="64b1130e719399c0a409e6996081433b16af8d9c89266c7aaa9849af70a1815feca91e13896f5ccc41451dc5759716d1c84882682de955822c30509de102f290";     TOMCAT_VERSION="9.0.123";     TOMCAT_FILENAME="apache-tomcat-${TOMCAT_VERSION}.tar.gz";     SUCCESS=;         mkdir -p "${DOWNLOAD_PATH_TOMCAT}" "${INSTALL_PATH_TOMCAT}";     for baseUrl in         https://dlcdn.apache.org/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin         https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin     ; do         if curl -LfsSo "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz "${baseUrl}/${TOMCAT_FILENAME}" && [ -s "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz ]; then             SUCCESS=1;             break;         fi;     done;     [ -n "$SUCCESS" ];     echo "${TOMCAT_CHECKSUM}  ${DOWNLOAD_PATH_TOMCAT}/tomcat.tar.gz" | sha512sum -c -;     tar -xf "${DOWNLOAD_PATH_TOMCAT}"/tomcat.tar.gz -C "${INSTALL_PATH_TOMCAT}" --strip-components=1;     rm -rf "${DOWNLOAD_PATH_TOMCAT}";         java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 15;     FULL=$( (java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     DST_CACHE=$(java -Xshareclasses:name=dry_run_scc,cacheDir=/opt/java/.scc,destroy 2>&1 || true);     SCC_SIZE=$(echo $SCC_SIZE | sed 's/.$//');     SCC_SIZE=$(awk "BEGIN {print int($SCC_SIZE * $FULL / 100.0)}");     [ "${SCC_SIZE}" -eq 0 ] && SCC_SIZE=1;     SCC_SIZE="${SCC_SIZE}m";     java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal,createLayer -Xscmx$SCC_SIZE -version;     unset OPENJ9_JAVA_OPTIONS;         export OPENJ9_JAVA_OPTIONS="-XX:+IProfileDuringStartupPhase -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,bootClassesOnly,nonFatal";     "${INSTALL_PATH_TOMCAT}"/bin/startup.sh;     sleep 20;     "${INSTALL_PATH_TOMCAT}"/bin/shutdown.sh -force;     sleep 5;     FULL=$( (java -Xshareclasses:name=openj9_system_scc,cacheDir=/opt/java/.scc,printallStats 2>&1 || true) | awk '/^Cache is [0-9.]*% .*full/ {print substr($3, 1, length($3)-1)}');     echo "SCC layer is $FULL% full.";     rm -rf "${INSTALL_PATH_TOMCAT}";     unset CATALINA_PID;     if [ -d "/opt/java/.scc" ]; then           chmod -R 0777 /opt/java/.scc;     fi;         echo "SCC generation phase completed"; # buildkit
```

-	Layers:
	-	`sha256:271631d07f782c495fc9120cde7cf58dae68fe353e7e8efa6e8a4ad67a2880ad`  
		Last Modified: Mon, 23 Nov 2026 20:06:42 GMT  
		Size: 41.9 MB (41874319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f4fe8422283e7e4c8ef9b50f6eefde14c7e7e24d6b9395b17708ed4eaa06567`  
		Last Modified: Mon, 23 Nov 2026 20:06:45 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b36b34f48b55b573066efffdf0070ff99819d6b4c1d0315ccc00dff43e09fb31`  
		Last Modified: Tue, 22 Dec 2026 01:50:12 GMT  
		Size: 24.2 MB (24200409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ec7dcb5d9d63547ebd807d063879841f95f363bd8ae27b6998b6ed5e982c2ec`  
		Last Modified: Tue, 22 Dec 2026 02:28:12 GMT  
		Size: 232.7 MB (232735029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d70b9d3a1ac6029a76289415d867caa71164619edeca0520d470e7878ae0d37`  
		Last Modified: Tue, 22 Dec 2026 02:28:08 GMT  
		Size: 6.4 MB (6424710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ibm-semeru-runtimes:open-17.0.21.10-jdk-resolute` - unknown; unknown

```console
$ docker pull ibm-semeru-runtimes@sha256:70105226382eb04648293cf2f03c966561b5b22e6df97d26757aa8c7bb88eb10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5288089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bed64ceae5a547a077bb4b2465de38195eb1ff5ef6fa856e786161c397f188f7`

```dockerfile
```

-	Layers:
	-	`sha256:f961d4bb875875aa4e11a6390593571ef5c72996044ace015b605d8a96068d9f`  
		Last Modified: Tue, 22 Dec 2026 02:28:08 GMT  
		Size: 5.3 MB (5261565 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:83373f472dd89541655d7b2b9477ff11db7c9e7b52cc6bfa3e917d4d99b36ae4`  
		Last Modified: Tue, 22 Dec 2026 02:28:08 GMT  
		Size: 26.5 KB (26524 bytes)  
		MIME: application/vnd.in-toto+json
