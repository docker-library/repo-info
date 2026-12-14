## `sonarqube:2026-lta-datacenter-app`

```console
$ docker pull sonarqube@sha256:965bf8adbb403c84db363989e1546296a5fa122b2b56687fc142e25b3b261615
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `sonarqube:2026-lta-datacenter-app` - linux; amd64

```console
$ docker pull sonarqube@sha256:33cdfe4bf8af0314bbc0dd15dd20c5956e0a976e323981de8721db4e8f3b3166
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.7 GB (1668818422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c09f0bf0286503658ffeacf6e5eebcffe1932560f23c584eda59358dcc77416e`
-	Entrypoint: `["\/opt\/sonarqube\/docker\/run.sh"]`
-	Default Command: `["\/opt\/sonarqube\/docker\/sonar.sh"]`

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
# Wed, 02 Dec 2026 05:09:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:09:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:09:58 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:09:58 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:09:58 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 02 Dec 2026 05:10:05 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        riscv64)          ESUM='24b41c3ece0ec72b07f95e04f2a150f7b0c645040843d3c32299cdd1e19fcb2d';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_riscv64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:10:06 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:10:06 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:10:06 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:10:06 GMT
CMD ["jshell"]
# Mon, 14 Dec 2026 19:48:52 GMT
LABEL io.k8s.description=SonarQube Server is a self-managed, automatic code review tool that systematically helps you deliver Clean Code.
# Mon, 14 Dec 2026 19:48:52 GMT
LABEL io.openshift.min-cpu=400m
# Mon, 14 Dec 2026 19:48:52 GMT
LABEL io.openshift.min-memory=2048M
# Mon, 14 Dec 2026 19:48:52 GMT
LABEL io.openshift.non-scalable=false
# Mon, 14 Dec 2026 19:48:52 GMT
LABEL io.openshift.tags=sonarqube,static-code-analysis,code-quality,clean-code
# Mon, 14 Dec 2026 19:48:52 GMT
LABEL org.opencontainers.image.url=https://github.com/SonarSource/docker-sonarqube
# Mon, 14 Dec 2026 19:48:52 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 19:48:52 GMT
ARG SONARQUBE_VERSION=2026.1.10.136923
# Mon, 14 Dec 2026 19:48:52 GMT
ARG SONARQUBE_ZIP_URL=https://binaries.sonarsource.com/CommercialDistribution/sonarqube-datacenter/sonarqube-datacenter-2026.1.10.136923.zip
# Mon, 14 Dec 2026 19:48:52 GMT
ENV DOCKER_RUNNING=true JAVA_HOME=/opt/java/openjdk SONARQUBE_HOME=/opt/sonarqube SONAR_VERSION=2026.1.10.136923 SQ_DATA_DIR=/opt/sonarqube/data SQ_EXTENSIONS_DIR=/opt/sonarqube/extensions SQ_LOGS_DIR=/opt/sonarqube/logs SQ_TEMP_DIR=/opt/sonarqube/temp SONAR_CLUSTER_NODE_TYPE=application SONAR_CLUSTER_ENABLED=true
# Mon, 14 Dec 2026 19:48:52 GMT
# ARGS: SONARQUBE_VERSION=2026.1.10.136923 SONARQUBE_ZIP_URL=https://binaries.sonarsource.com/CommercialDistribution/sonarqube-datacenter/sonarqube-datacenter-2026.1.10.136923.zip
RUN set -eux;     deluser ubuntu;     useradd --system --uid 1000 --gid 0 sonarqube;     apt-get update;     apt-get --no-install-recommends -y install         bash         ca-certificates         curl         fonts-dejavu         gnupg         iproute2         unzip;     echo "networkaddress.cache.ttl=5" >> "${JAVA_HOME}/conf/security/java.security";     sed --in-place --expression="s?securerandom.source=file:/dev/random?securerandom.source=file:/dev/urandom?g" "${JAVA_HOME}/conf/security/java.security";     emsign_g3_alias='cn_emsign_ecc_root_ca__g3,o_emudhra_technologies_limited,ou_emsign_pki,c_in [jdk]';     emsign_g3_sha256='86:A1:EC:BA:08:9C:4A:8D:3B:BE:27:34:C6:12:BA:34:1D:81:3E:04:3C:F9:E8:A8:62:CD:5C:57:A3:6B:BE:6B';     if keytool -list -cacerts -storepass changeit -alias "${emsign_g3_alias}" > /dev/null 2>&1; then         keytool -delete -cacerts -storepass changeit -alias "${emsign_g3_alias}";     fi;     keytool -list -cacerts -storepass changeit > /tmp/cacerts.txt;     if grep -q "${emsign_g3_sha256}" /tmp/cacerts.txt; then         echo "emSign ECC Root CA - G3 is still trusted by the JDK" >&2; exit 1;     fi;     rm /tmp/cacerts.txt;     if [ -e /etc/ssl/certs/emSign_ECC_Root_CA_-_G3.pem ]; then         echo "emSign ECC Root CA - G3 is still trusted by the OS"             "(ca-certificates $(dpkg-query -W -f='${Version}' ca-certificates))" >&2;         exit 1;     fi;     for server in $(shuf -e hkps://keyserver.ubuntu.com) ; do         gpg --batch --keyserver "${server}" --recv-keys 679F1EE92B19609DE816FDE81DB198F93525EC1A && break || : ;     done;     mkdir --parents /opt;     cd /opt;     curl --proto "=https" --fail --output sonarqube.zip --silent --show-error "${SONARQUBE_ZIP_URL}";     curl --proto "=https" --fail --output sonarqube.zip.asc --silent --show-error "${SONARQUBE_ZIP_URL}.asc";     gpg --batch --verify sonarqube.zip.asc sonarqube.zip;     unzip -q sonarqube.zip;     mv "sonarqube-${SONARQUBE_VERSION}" sonarqube;     rm sonarqube.zip*;     rm -rf ${SONARQUBE_HOME}/bin/*;     ln -s "${SONARQUBE_HOME}/lib/sonar-application-${SONARQUBE_VERSION}.jar" "${SONARQUBE_HOME}/lib/sonarqube.jar";     chown -R sonarqube:root ${SONARQUBE_HOME};     chown -R sonarqube:root "${SQ_DATA_DIR}" "${SQ_EXTENSIONS_DIR}" "${SQ_LOGS_DIR}" "${SQ_TEMP_DIR}";     chmod -R 550 ${SONARQUBE_HOME};     chmod -R 770 "${SQ_DATA_DIR}" "${SQ_EXTENSIONS_DIR}" "${SQ_LOGS_DIR}" "${SQ_TEMP_DIR}";     apt-get remove -y gnupg unzip;     rm -rf /var/lib/apt/lists/*; # buildkit
# Mon, 14 Dec 2026 19:48:52 GMT
VOLUME [/opt/sonarqube/data /opt/sonarqube/extensions /opt/sonarqube/logs /opt/sonarqube/temp]
# Mon, 14 Dec 2026 19:48:52 GMT
COPY --chown=root:root --chmod=555 run.sh sonar.sh /opt/sonarqube/docker/ # buildkit
# Mon, 14 Dec 2026 19:48:52 GMT
WORKDIR /opt/sonarqube
# Mon, 14 Dec 2026 19:48:52 GMT
EXPOSE map[9000/tcp:{}]
# Mon, 14 Dec 2026 19:48:52 GMT
USER sonarqube
# Mon, 14 Dec 2026 19:48:52 GMT
STOPSIGNAL SIGINT
# Mon, 14 Dec 2026 19:48:52 GMT
ENTRYPOINT ["/opt/sonarqube/docker/run.sh"]
# Mon, 14 Dec 2026 19:48:52 GMT
CMD ["/opt/sonarqube/docker/sonar.sh"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4aa4b1264ebc84380bf9dbbcf092af7ead5fd8debc64464ef26b62cd51395f3`  
		Last Modified: Wed, 02 Dec 2026 05:10:23 GMT  
		Size: 25.4 MB (25359865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c31f24a4033e9d5df7492c7393de341554fee691ae20694dde7c19b2f884bd23`  
		Last Modified: Wed, 02 Dec 2026 05:10:26 GMT  
		Size: 158.5 MB (158450371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f32740a04ed0c4cf511b91760f5d646ada3a20e396c02ab1fad296fdf96f30a1`  
		Last Modified: Wed, 02 Dec 2026 05:10:23 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78e594794b53497d1e5e7807ee23cacca13ec281911cc072be90fd532f61c938`  
		Last Modified: Wed, 02 Dec 2026 05:10:22 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3057212dd3482b0b026fc14c590888dcb07bbf48a54cbd1817947337a07b56c0`  
		Last Modified: Mon, 14 Dec 2026 19:50:27 GMT  
		Size: 1.5 GB (1455210700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8055cfac0a7abaa26e1c5725ad01d142e3cd765f160eca55b3e97933d273031f`  
		Last Modified: Mon, 14 Dec 2026 19:50:01 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sonarqube:2026-lta-datacenter-app` - unknown; unknown

```console
$ docker pull sonarqube@sha256:f99e675530ef19f446dc77f1820903de9b5cd3d2a8aada9cfd3b4138815d2571
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5104658 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:919ba6e1fb4d6d83a96ee3e1bf0c631a2ba0b0f3d54e1a6fcd0e53159280e5d8`

```dockerfile
```

-	Layers:
	-	`sha256:ca4e62fa5e19014b229054ff1c7622ff7725a88d801da9734ad5ac387e525427`  
		Last Modified: Mon, 14 Dec 2026 19:50:01 GMT  
		Size: 5.1 MB (5081664 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a72fb678ce04dc44828665228e203cfcb6faad9cb2ca9e2d037945984e1c03f7`  
		Last Modified: Mon, 14 Dec 2026 19:50:01 GMT  
		Size: 23.0 KB (22994 bytes)  
		MIME: application/vnd.in-toto+json

### `sonarqube:2026-lta-datacenter-app` - linux; arm64 variant v8

```console
$ docker pull sonarqube@sha256:25eec1121479614d5875b9372e6e54300144c85ea33fe6307593d050e3c584bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.7 GB (1667336400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a845abda014dfb79b19504352378ad65ab7bb1408ef464c6792cc72905d0bf93`
-	Entrypoint: `["\/opt\/sonarqube\/docker\/run.sh"]`
-	Default Command: `["\/opt\/sonarqube\/docker\/sonar.sh"]`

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
# Wed, 02 Dec 2026 05:09:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:09:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:09:44 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:09:44 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:09:44 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 02 Dec 2026 05:09:52 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        riscv64)          ESUM='24b41c3ece0ec72b07f95e04f2a150f7b0c645040843d3c32299cdd1e19fcb2d';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_riscv64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:09:53 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:09:53 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:09:53 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:09:53 GMT
CMD ["jshell"]
# Mon, 14 Dec 2026 19:48:38 GMT
LABEL io.k8s.description=SonarQube Server is a self-managed, automatic code review tool that systematically helps you deliver Clean Code.
# Mon, 14 Dec 2026 19:48:38 GMT
LABEL io.openshift.min-cpu=400m
# Mon, 14 Dec 2026 19:48:38 GMT
LABEL io.openshift.min-memory=2048M
# Mon, 14 Dec 2026 19:48:38 GMT
LABEL io.openshift.non-scalable=false
# Mon, 14 Dec 2026 19:48:38 GMT
LABEL io.openshift.tags=sonarqube,static-code-analysis,code-quality,clean-code
# Mon, 14 Dec 2026 19:48:38 GMT
LABEL org.opencontainers.image.url=https://github.com/SonarSource/docker-sonarqube
# Mon, 14 Dec 2026 19:48:38 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 19:48:38 GMT
ARG SONARQUBE_VERSION=2026.1.10.136923
# Mon, 14 Dec 2026 19:48:38 GMT
ARG SONARQUBE_ZIP_URL=https://binaries.sonarsource.com/CommercialDistribution/sonarqube-datacenter/sonarqube-datacenter-2026.1.10.136923.zip
# Mon, 14 Dec 2026 19:48:38 GMT
ENV DOCKER_RUNNING=true JAVA_HOME=/opt/java/openjdk SONARQUBE_HOME=/opt/sonarqube SONAR_VERSION=2026.1.10.136923 SQ_DATA_DIR=/opt/sonarqube/data SQ_EXTENSIONS_DIR=/opt/sonarqube/extensions SQ_LOGS_DIR=/opt/sonarqube/logs SQ_TEMP_DIR=/opt/sonarqube/temp SONAR_CLUSTER_NODE_TYPE=application SONAR_CLUSTER_ENABLED=true
# Mon, 14 Dec 2026 19:48:38 GMT
# ARGS: SONARQUBE_VERSION=2026.1.10.136923 SONARQUBE_ZIP_URL=https://binaries.sonarsource.com/CommercialDistribution/sonarqube-datacenter/sonarqube-datacenter-2026.1.10.136923.zip
RUN set -eux;     deluser ubuntu;     useradd --system --uid 1000 --gid 0 sonarqube;     apt-get update;     apt-get --no-install-recommends -y install         bash         ca-certificates         curl         fonts-dejavu         gnupg         iproute2         unzip;     echo "networkaddress.cache.ttl=5" >> "${JAVA_HOME}/conf/security/java.security";     sed --in-place --expression="s?securerandom.source=file:/dev/random?securerandom.source=file:/dev/urandom?g" "${JAVA_HOME}/conf/security/java.security";     emsign_g3_alias='cn_emsign_ecc_root_ca__g3,o_emudhra_technologies_limited,ou_emsign_pki,c_in [jdk]';     emsign_g3_sha256='86:A1:EC:BA:08:9C:4A:8D:3B:BE:27:34:C6:12:BA:34:1D:81:3E:04:3C:F9:E8:A8:62:CD:5C:57:A3:6B:BE:6B';     if keytool -list -cacerts -storepass changeit -alias "${emsign_g3_alias}" > /dev/null 2>&1; then         keytool -delete -cacerts -storepass changeit -alias "${emsign_g3_alias}";     fi;     keytool -list -cacerts -storepass changeit > /tmp/cacerts.txt;     if grep -q "${emsign_g3_sha256}" /tmp/cacerts.txt; then         echo "emSign ECC Root CA - G3 is still trusted by the JDK" >&2; exit 1;     fi;     rm /tmp/cacerts.txt;     if [ -e /etc/ssl/certs/emSign_ECC_Root_CA_-_G3.pem ]; then         echo "emSign ECC Root CA - G3 is still trusted by the OS"             "(ca-certificates $(dpkg-query -W -f='${Version}' ca-certificates))" >&2;         exit 1;     fi;     for server in $(shuf -e hkps://keyserver.ubuntu.com) ; do         gpg --batch --keyserver "${server}" --recv-keys 679F1EE92B19609DE816FDE81DB198F93525EC1A && break || : ;     done;     mkdir --parents /opt;     cd /opt;     curl --proto "=https" --fail --output sonarqube.zip --silent --show-error "${SONARQUBE_ZIP_URL}";     curl --proto "=https" --fail --output sonarqube.zip.asc --silent --show-error "${SONARQUBE_ZIP_URL}.asc";     gpg --batch --verify sonarqube.zip.asc sonarqube.zip;     unzip -q sonarqube.zip;     mv "sonarqube-${SONARQUBE_VERSION}" sonarqube;     rm sonarqube.zip*;     rm -rf ${SONARQUBE_HOME}/bin/*;     ln -s "${SONARQUBE_HOME}/lib/sonar-application-${SONARQUBE_VERSION}.jar" "${SONARQUBE_HOME}/lib/sonarqube.jar";     chown -R sonarqube:root ${SONARQUBE_HOME};     chown -R sonarqube:root "${SQ_DATA_DIR}" "${SQ_EXTENSIONS_DIR}" "${SQ_LOGS_DIR}" "${SQ_TEMP_DIR}";     chmod -R 550 ${SONARQUBE_HOME};     chmod -R 770 "${SQ_DATA_DIR}" "${SQ_EXTENSIONS_DIR}" "${SQ_LOGS_DIR}" "${SQ_TEMP_DIR}";     apt-get remove -y gnupg unzip;     rm -rf /var/lib/apt/lists/*; # buildkit
# Mon, 14 Dec 2026 19:48:38 GMT
VOLUME [/opt/sonarqube/data /opt/sonarqube/extensions /opt/sonarqube/logs /opt/sonarqube/temp]
# Mon, 14 Dec 2026 19:48:38 GMT
COPY --chown=root:root --chmod=555 run.sh sonar.sh /opt/sonarqube/docker/ # buildkit
# Mon, 14 Dec 2026 19:48:38 GMT
WORKDIR /opt/sonarqube
# Mon, 14 Dec 2026 19:48:38 GMT
EXPOSE map[9000/tcp:{}]
# Mon, 14 Dec 2026 19:48:38 GMT
USER sonarqube
# Mon, 14 Dec 2026 19:48:38 GMT
STOPSIGNAL SIGINT
# Mon, 14 Dec 2026 19:48:38 GMT
ENTRYPOINT ["/opt/sonarqube/docker/run.sh"]
# Mon, 14 Dec 2026 19:48:38 GMT
CMD ["/opt/sonarqube/docker/sonar.sh"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6740cdd7fb0db28eb3ee1d4d4c7e258793bf80f363867d505b2d6abec6eb8aa`  
		Last Modified: Wed, 02 Dec 2026 05:10:12 GMT  
		Size: 26.4 MB (26418464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce080ba30c7cbc6bd7e62c43876a9c81f295a81b3f733be9bfaef2c74193c462`  
		Last Modified: Wed, 02 Dec 2026 05:10:15 GMT  
		Size: 156.7 MB (156726946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b54d9cb08618f09be63d64f927c307b84b82b20deeb096e2e073455358462b3`  
		Last Modified: Wed, 02 Dec 2026 05:10:11 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a512774b6c842666ebd4662278347bbf96210b0245bb7d2ea9ab54e1053dd6`  
		Last Modified: Wed, 02 Dec 2026 05:10:11 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0b81a292ef576d637d2dd8afbc72ff651e3d39ad1a23985642164b1bd218bca`  
		Last Modified: Mon, 14 Dec 2026 19:50:21 GMT  
		Size: 1.5 GB (1455222943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4078c77cf78c5e1ae35e05d840486ca4ca37ceaf1b50e9843552f44ae6d2239`  
		Last Modified: Mon, 14 Dec 2026 19:49:49 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sonarqube:2026-lta-datacenter-app` - unknown; unknown

```console
$ docker pull sonarqube@sha256:8db1d81866ab0f45800fc751b3fa80379ef58cf58f391c5fd4eed50b9677acf2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5236270 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0808e49b451be86fe4bb49fd8cd45aabee590be55586e05a5517b91fa2e3af6a`

```dockerfile
```

-	Layers:
	-	`sha256:1741d63e998d681f6529572e1193a950cb9814b6ac0cf19b27da5ac01137d39d`  
		Last Modified: Mon, 14 Dec 2026 19:49:50 GMT  
		Size: 5.2 MB (5213183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2629fedb2a0051e134296231f46cf988042759cba2763edeaffaed58a81a7695`  
		Last Modified: Mon, 14 Dec 2026 19:49:49 GMT  
		Size: 23.1 KB (23087 bytes)  
		MIME: application/vnd.in-toto+json
