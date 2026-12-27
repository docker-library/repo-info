<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `bonita`

-	[`bonita:11.1`](#bonita111)
-	[`bonita:11.1.6`](#bonita1116)
-	[`bonita:2026.2`](#bonita20262)
-	[`bonita:2026.2-u6`](#bonita20262-u6)
-	[`bonita:latest`](#bonitalatest)

## `bonita:11.1`

```console
$ docker pull bonita@sha256:cf67e163c7e003a5be966f9230794e1b5614c43da412e9c716adbc0ce85cecf0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `bonita:11.1` - linux; amd64

```console
$ docker pull bonita@sha256:f37f3e01f9b350b37cad41bed3769d0cd2c204e38da10d818ab9a25312a0e158
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.3 MB (190330256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b914bf57757778937bcf003f027e4662ac15d036f231fb84720584075b0e1b67`
-	Entrypoint: `["\/__cacert_entrypoint.sh","\/opt\/files\/startup.sh"]`
-	Default Command: `["\/opt\/bonita\/server\/bin\/catalina.sh","run"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 17:43:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 17:43:38 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 17:43:38 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 20 Nov 2026 17:43:42 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        aarch64)          ESUM='0236751150c82f1ef91be8cc32a36091a95e97650285fea848f2bb82311e5da7';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_alpine-linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='72835f41a468ae949fc058f8ec6a73d303ca3e5ea165621e08aacb36bb537bba';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_alpine-linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Sat, 26 Dec 2026 22:59:41 GMT
LABEL maintainer=Bonitasoft Runtime team <rd.engine@bonitasoft.com>
# Sat, 26 Dec 2026 22:59:41 GMT
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
RUN mkdir /opt/custom-init.d/ # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
RUN addgroup -S -g 1000 bonita  && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_VERSION
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BRANDING_VERSION
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_SHA256
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BASE_URL
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_URL
# Sat, 26 Dec 2026 22:59:41 GMT
ARG PROGRADE_VERSION=1.1.1
# Sat, 26 Dec 2026 22:59:41 GMT
ARG PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_VERSION=11.1.6
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BRANDING_VERSION=2026.2-u6
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1
# Sat, 26 Dec 2026 22:59:41 GMT
ENV ZIP_FILE=BonitaCommunity-2026.2-u6.zip
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip
# Sat, 26 Dec 2026 22:59:42 GMT
# ARGS: BONITA_VERSION=11.1.6 BRANDING_VERSION=2026.2-u6 BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1 BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN mkdir /opt/files # buildkit
# Sat, 26 Dec 2026 22:59:42 GMT
COPY files /opt/files # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
# ARGS: BONITA_VERSION=11.1.6 BRANDING_VERSION=2026.2-u6 BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1 BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then       echo "File already present in /opt/files";     else       curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip       && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -;     fi   && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/   && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita   && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION}   && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip   && mkdir -p /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/logs/   && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/   && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/conf/prograde   && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/   && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar   && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c -   && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar   && chown -R bonita:bonita /opt/bonita   && chmod go+w /opt/   && chmod -R +rX /opt   && chmod go+w /opt/bonita   && chmod 777 /opt/bonita/server/logs   && chmod 777 /opt/bonita/logs/   && chmod 777 /opt/bonita/server/temp   && chmod 777 /opt/bonita/server/work   && chmod -R go+w /opt/bonita/server/conf   && chmod -R go+w /opt/bonita/server/bin   && chmod -R go+w /opt/bonita/server/lib/bonita   && chmod -R go+w /opt/bonita/setup # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API_USERNAME=http-api
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API_PASSWORD=
# Sat, 26 Dec 2026 22:59:45 GMT
ENV MONITORING_USERNAME=monitoring
# Sat, 26 Dec 2026 22:59:45 GMT
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
# Sat, 26 Dec 2026 22:59:45 GMT
ENV JMX_REMOTE_ACCESS=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV REMOTE_IP_VALVE_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV PRO_GRADE=true
# Sat, 26 Dec 2026 22:59:45 GMT
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_FILES_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_MAX_DAYS=30
# Sat, 26 Dec 2026 22:59:45 GMT
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_MAX_THREADS=20
# Sat, 26 Dec 2026 22:59:45 GMT
COPY templates /opt/templates # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
EXPOSE map[8080/tcp:{} 9000/tcp:{}]
# Sat, 26 Dec 2026 22:59:45 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh" "/opt/files/startup.sh"]
# Sat, 26 Dec 2026 22:59:45 GMT
CMD ["/opt/bonita/server/bin/catalina.sh" "run"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb99678e5a4c511e3ce1704bb2dab11f55fdcb4884a6cb5f7f1d0331af55ebda`  
		Last Modified: Fri, 20 Nov 2026 17:43:54 GMT  
		Size: 19.5 MB (19454240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89406ef15e5060d1ed62be38f450c33ae6a7bee6e62288d1224878fb28ecee15`  
		Last Modified: Fri, 20 Nov 2026 17:43:55 GMT  
		Size: 53.4 MB (53385968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c3a5aabfc1c1e68cd531da3cbb8ebaaafc5555be34c42d4b28a6c8759d6f17b`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2db787ed6893691295d0621cc1eef284322e32579d35485522037222b0656ad6`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b5215e6a606bb5d4ce0e63167b76aacb4f4aa4dcab6b05141641b35946f80ed`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 1.6 MB (1596588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c99b797827835aa96397f8652ffaaee3f4c33d5c1e90ef06303069a60e135d48`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5bffb7e3a9b69128cc7708c4ae24df3db8e13d938dd87478a3abbefe7f646ea`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 946.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6b89d22e2f28d907dd3b170a41199020750f20db103c4d72f0d0e13763c223c`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e0471adff46614cc6ffe6d251bce39e905a7643d0fb45cbd42a31999ffad5e`  
		Last Modified: Sat, 26 Dec 2026 23:00:23 GMT  
		Size: 6.4 KB (6446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1854f5f1b66aa5dcfa53e8a1fb16830e03d297a5e36bbeca14ff84fe06792fc`  
		Last Modified: Sat, 26 Dec 2026 23:00:26 GMT  
		Size: 112.0 MB (112023621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d26689de4d725a40be975dc99475e62943a433e15aa68ebefaa21cc66c7c823d`  
		Last Modified: Sat, 26 Dec 2026 23:00:24 GMT  
		Size: 5.9 KB (5949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bonita:11.1` - unknown; unknown

```console
$ docker pull bonita@sha256:5dbbe589b625bc8199e6211bdf59be5f2bfe4a0cd5ae39d2986bd75c89a4dba0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 MB (1401887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0605adef0a2f0e2ae6be3a5b8b2b64e66bd0522bff0c0bd045637b7f01d7f81c`

```dockerfile
```

-	Layers:
	-	`sha256:e486ef26f2ce6a322c9f76b2c7a548ceab727d8eee8a60776c95ff3299e84c0f`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 1.4 MB (1370594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:630b0fafab5699d0eb632d3be6ff8cf79d2a4090cdea8430a445e8749ffa077a`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 31.3 KB (31293 bytes)  
		MIME: application/vnd.in-toto+json

## `bonita:11.1.6`

```console
$ docker pull bonita@sha256:cf67e163c7e003a5be966f9230794e1b5614c43da412e9c716adbc0ce85cecf0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `bonita:11.1.6` - linux; amd64

```console
$ docker pull bonita@sha256:f37f3e01f9b350b37cad41bed3769d0cd2c204e38da10d818ab9a25312a0e158
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.3 MB (190330256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b914bf57757778937bcf003f027e4662ac15d036f231fb84720584075b0e1b67`
-	Entrypoint: `["\/__cacert_entrypoint.sh","\/opt\/files\/startup.sh"]`
-	Default Command: `["\/opt\/bonita\/server\/bin\/catalina.sh","run"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 17:43:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 17:43:38 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 17:43:38 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 20 Nov 2026 17:43:42 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        aarch64)          ESUM='0236751150c82f1ef91be8cc32a36091a95e97650285fea848f2bb82311e5da7';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_alpine-linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='72835f41a468ae949fc058f8ec6a73d303ca3e5ea165621e08aacb36bb537bba';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_alpine-linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Sat, 26 Dec 2026 22:59:41 GMT
LABEL maintainer=Bonitasoft Runtime team <rd.engine@bonitasoft.com>
# Sat, 26 Dec 2026 22:59:41 GMT
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
RUN mkdir /opt/custom-init.d/ # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
RUN addgroup -S -g 1000 bonita  && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_VERSION
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BRANDING_VERSION
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_SHA256
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BASE_URL
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_URL
# Sat, 26 Dec 2026 22:59:41 GMT
ARG PROGRADE_VERSION=1.1.1
# Sat, 26 Dec 2026 22:59:41 GMT
ARG PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_VERSION=11.1.6
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BRANDING_VERSION=2026.2-u6
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1
# Sat, 26 Dec 2026 22:59:41 GMT
ENV ZIP_FILE=BonitaCommunity-2026.2-u6.zip
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip
# Sat, 26 Dec 2026 22:59:42 GMT
# ARGS: BONITA_VERSION=11.1.6 BRANDING_VERSION=2026.2-u6 BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1 BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN mkdir /opt/files # buildkit
# Sat, 26 Dec 2026 22:59:42 GMT
COPY files /opt/files # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
# ARGS: BONITA_VERSION=11.1.6 BRANDING_VERSION=2026.2-u6 BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1 BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then       echo "File already present in /opt/files";     else       curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip       && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -;     fi   && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/   && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita   && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION}   && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip   && mkdir -p /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/logs/   && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/   && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/conf/prograde   && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/   && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar   && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c -   && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar   && chown -R bonita:bonita /opt/bonita   && chmod go+w /opt/   && chmod -R +rX /opt   && chmod go+w /opt/bonita   && chmod 777 /opt/bonita/server/logs   && chmod 777 /opt/bonita/logs/   && chmod 777 /opt/bonita/server/temp   && chmod 777 /opt/bonita/server/work   && chmod -R go+w /opt/bonita/server/conf   && chmod -R go+w /opt/bonita/server/bin   && chmod -R go+w /opt/bonita/server/lib/bonita   && chmod -R go+w /opt/bonita/setup # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API_USERNAME=http-api
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API_PASSWORD=
# Sat, 26 Dec 2026 22:59:45 GMT
ENV MONITORING_USERNAME=monitoring
# Sat, 26 Dec 2026 22:59:45 GMT
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
# Sat, 26 Dec 2026 22:59:45 GMT
ENV JMX_REMOTE_ACCESS=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV REMOTE_IP_VALVE_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV PRO_GRADE=true
# Sat, 26 Dec 2026 22:59:45 GMT
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_FILES_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_MAX_DAYS=30
# Sat, 26 Dec 2026 22:59:45 GMT
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_MAX_THREADS=20
# Sat, 26 Dec 2026 22:59:45 GMT
COPY templates /opt/templates # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
EXPOSE map[8080/tcp:{} 9000/tcp:{}]
# Sat, 26 Dec 2026 22:59:45 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh" "/opt/files/startup.sh"]
# Sat, 26 Dec 2026 22:59:45 GMT
CMD ["/opt/bonita/server/bin/catalina.sh" "run"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb99678e5a4c511e3ce1704bb2dab11f55fdcb4884a6cb5f7f1d0331af55ebda`  
		Last Modified: Fri, 20 Nov 2026 17:43:54 GMT  
		Size: 19.5 MB (19454240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89406ef15e5060d1ed62be38f450c33ae6a7bee6e62288d1224878fb28ecee15`  
		Last Modified: Fri, 20 Nov 2026 17:43:55 GMT  
		Size: 53.4 MB (53385968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c3a5aabfc1c1e68cd531da3cbb8ebaaafc5555be34c42d4b28a6c8759d6f17b`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2db787ed6893691295d0621cc1eef284322e32579d35485522037222b0656ad6`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b5215e6a606bb5d4ce0e63167b76aacb4f4aa4dcab6b05141641b35946f80ed`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 1.6 MB (1596588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c99b797827835aa96397f8652ffaaee3f4c33d5c1e90ef06303069a60e135d48`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5bffb7e3a9b69128cc7708c4ae24df3db8e13d938dd87478a3abbefe7f646ea`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 946.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6b89d22e2f28d907dd3b170a41199020750f20db103c4d72f0d0e13763c223c`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e0471adff46614cc6ffe6d251bce39e905a7643d0fb45cbd42a31999ffad5e`  
		Last Modified: Sat, 26 Dec 2026 23:00:23 GMT  
		Size: 6.4 KB (6446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1854f5f1b66aa5dcfa53e8a1fb16830e03d297a5e36bbeca14ff84fe06792fc`  
		Last Modified: Sat, 26 Dec 2026 23:00:26 GMT  
		Size: 112.0 MB (112023621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d26689de4d725a40be975dc99475e62943a433e15aa68ebefaa21cc66c7c823d`  
		Last Modified: Sat, 26 Dec 2026 23:00:24 GMT  
		Size: 5.9 KB (5949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bonita:11.1.6` - unknown; unknown

```console
$ docker pull bonita@sha256:5dbbe589b625bc8199e6211bdf59be5f2bfe4a0cd5ae39d2986bd75c89a4dba0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 MB (1401887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0605adef0a2f0e2ae6be3a5b8b2b64e66bd0522bff0c0bd045637b7f01d7f81c`

```dockerfile
```

-	Layers:
	-	`sha256:e486ef26f2ce6a322c9f76b2c7a548ceab727d8eee8a60776c95ff3299e84c0f`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 1.4 MB (1370594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:630b0fafab5699d0eb632d3be6ff8cf79d2a4090cdea8430a445e8749ffa077a`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 31.3 KB (31293 bytes)  
		MIME: application/vnd.in-toto+json

## `bonita:2026.2`

```console
$ docker pull bonita@sha256:cf67e163c7e003a5be966f9230794e1b5614c43da412e9c716adbc0ce85cecf0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `bonita:2026.2` - linux; amd64

```console
$ docker pull bonita@sha256:f37f3e01f9b350b37cad41bed3769d0cd2c204e38da10d818ab9a25312a0e158
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.3 MB (190330256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b914bf57757778937bcf003f027e4662ac15d036f231fb84720584075b0e1b67`
-	Entrypoint: `["\/__cacert_entrypoint.sh","\/opt\/files\/startup.sh"]`
-	Default Command: `["\/opt\/bonita\/server\/bin\/catalina.sh","run"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 17:43:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 17:43:38 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 17:43:38 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 20 Nov 2026 17:43:42 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        aarch64)          ESUM='0236751150c82f1ef91be8cc32a36091a95e97650285fea848f2bb82311e5da7';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_alpine-linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='72835f41a468ae949fc058f8ec6a73d303ca3e5ea165621e08aacb36bb537bba';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_alpine-linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Sat, 26 Dec 2026 22:59:41 GMT
LABEL maintainer=Bonitasoft Runtime team <rd.engine@bonitasoft.com>
# Sat, 26 Dec 2026 22:59:41 GMT
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
RUN mkdir /opt/custom-init.d/ # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
RUN addgroup -S -g 1000 bonita  && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_VERSION
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BRANDING_VERSION
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_SHA256
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BASE_URL
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_URL
# Sat, 26 Dec 2026 22:59:41 GMT
ARG PROGRADE_VERSION=1.1.1
# Sat, 26 Dec 2026 22:59:41 GMT
ARG PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_VERSION=11.1.6
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BRANDING_VERSION=2026.2-u6
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1
# Sat, 26 Dec 2026 22:59:41 GMT
ENV ZIP_FILE=BonitaCommunity-2026.2-u6.zip
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip
# Sat, 26 Dec 2026 22:59:42 GMT
# ARGS: BONITA_VERSION=11.1.6 BRANDING_VERSION=2026.2-u6 BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1 BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN mkdir /opt/files # buildkit
# Sat, 26 Dec 2026 22:59:42 GMT
COPY files /opt/files # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
# ARGS: BONITA_VERSION=11.1.6 BRANDING_VERSION=2026.2-u6 BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1 BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then       echo "File already present in /opt/files";     else       curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip       && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -;     fi   && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/   && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita   && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION}   && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip   && mkdir -p /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/logs/   && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/   && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/conf/prograde   && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/   && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar   && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c -   && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar   && chown -R bonita:bonita /opt/bonita   && chmod go+w /opt/   && chmod -R +rX /opt   && chmod go+w /opt/bonita   && chmod 777 /opt/bonita/server/logs   && chmod 777 /opt/bonita/logs/   && chmod 777 /opt/bonita/server/temp   && chmod 777 /opt/bonita/server/work   && chmod -R go+w /opt/bonita/server/conf   && chmod -R go+w /opt/bonita/server/bin   && chmod -R go+w /opt/bonita/server/lib/bonita   && chmod -R go+w /opt/bonita/setup # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API_USERNAME=http-api
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API_PASSWORD=
# Sat, 26 Dec 2026 22:59:45 GMT
ENV MONITORING_USERNAME=monitoring
# Sat, 26 Dec 2026 22:59:45 GMT
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
# Sat, 26 Dec 2026 22:59:45 GMT
ENV JMX_REMOTE_ACCESS=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV REMOTE_IP_VALVE_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV PRO_GRADE=true
# Sat, 26 Dec 2026 22:59:45 GMT
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_FILES_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_MAX_DAYS=30
# Sat, 26 Dec 2026 22:59:45 GMT
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_MAX_THREADS=20
# Sat, 26 Dec 2026 22:59:45 GMT
COPY templates /opt/templates # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
EXPOSE map[8080/tcp:{} 9000/tcp:{}]
# Sat, 26 Dec 2026 22:59:45 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh" "/opt/files/startup.sh"]
# Sat, 26 Dec 2026 22:59:45 GMT
CMD ["/opt/bonita/server/bin/catalina.sh" "run"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb99678e5a4c511e3ce1704bb2dab11f55fdcb4884a6cb5f7f1d0331af55ebda`  
		Last Modified: Fri, 20 Nov 2026 17:43:54 GMT  
		Size: 19.5 MB (19454240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89406ef15e5060d1ed62be38f450c33ae6a7bee6e62288d1224878fb28ecee15`  
		Last Modified: Fri, 20 Nov 2026 17:43:55 GMT  
		Size: 53.4 MB (53385968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c3a5aabfc1c1e68cd531da3cbb8ebaaafc5555be34c42d4b28a6c8759d6f17b`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2db787ed6893691295d0621cc1eef284322e32579d35485522037222b0656ad6`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b5215e6a606bb5d4ce0e63167b76aacb4f4aa4dcab6b05141641b35946f80ed`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 1.6 MB (1596588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c99b797827835aa96397f8652ffaaee3f4c33d5c1e90ef06303069a60e135d48`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5bffb7e3a9b69128cc7708c4ae24df3db8e13d938dd87478a3abbefe7f646ea`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 946.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6b89d22e2f28d907dd3b170a41199020750f20db103c4d72f0d0e13763c223c`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e0471adff46614cc6ffe6d251bce39e905a7643d0fb45cbd42a31999ffad5e`  
		Last Modified: Sat, 26 Dec 2026 23:00:23 GMT  
		Size: 6.4 KB (6446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1854f5f1b66aa5dcfa53e8a1fb16830e03d297a5e36bbeca14ff84fe06792fc`  
		Last Modified: Sat, 26 Dec 2026 23:00:26 GMT  
		Size: 112.0 MB (112023621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d26689de4d725a40be975dc99475e62943a433e15aa68ebefaa21cc66c7c823d`  
		Last Modified: Sat, 26 Dec 2026 23:00:24 GMT  
		Size: 5.9 KB (5949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bonita:2026.2` - unknown; unknown

```console
$ docker pull bonita@sha256:5dbbe589b625bc8199e6211bdf59be5f2bfe4a0cd5ae39d2986bd75c89a4dba0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 MB (1401887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0605adef0a2f0e2ae6be3a5b8b2b64e66bd0522bff0c0bd045637b7f01d7f81c`

```dockerfile
```

-	Layers:
	-	`sha256:e486ef26f2ce6a322c9f76b2c7a548ceab727d8eee8a60776c95ff3299e84c0f`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 1.4 MB (1370594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:630b0fafab5699d0eb632d3be6ff8cf79d2a4090cdea8430a445e8749ffa077a`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 31.3 KB (31293 bytes)  
		MIME: application/vnd.in-toto+json

## `bonita:2026.2-u6`

```console
$ docker pull bonita@sha256:cf67e163c7e003a5be966f9230794e1b5614c43da412e9c716adbc0ce85cecf0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `bonita:2026.2-u6` - linux; amd64

```console
$ docker pull bonita@sha256:f37f3e01f9b350b37cad41bed3769d0cd2c204e38da10d818ab9a25312a0e158
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.3 MB (190330256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b914bf57757778937bcf003f027e4662ac15d036f231fb84720584075b0e1b67`
-	Entrypoint: `["\/__cacert_entrypoint.sh","\/opt\/files\/startup.sh"]`
-	Default Command: `["\/opt\/bonita\/server\/bin\/catalina.sh","run"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 17:43:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 17:43:38 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 17:43:38 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 20 Nov 2026 17:43:42 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        aarch64)          ESUM='0236751150c82f1ef91be8cc32a36091a95e97650285fea848f2bb82311e5da7';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_alpine-linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='72835f41a468ae949fc058f8ec6a73d303ca3e5ea165621e08aacb36bb537bba';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_alpine-linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Sat, 26 Dec 2026 22:59:41 GMT
LABEL maintainer=Bonitasoft Runtime team <rd.engine@bonitasoft.com>
# Sat, 26 Dec 2026 22:59:41 GMT
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
RUN mkdir /opt/custom-init.d/ # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
RUN addgroup -S -g 1000 bonita  && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_VERSION
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BRANDING_VERSION
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_SHA256
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BASE_URL
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_URL
# Sat, 26 Dec 2026 22:59:41 GMT
ARG PROGRADE_VERSION=1.1.1
# Sat, 26 Dec 2026 22:59:41 GMT
ARG PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_VERSION=11.1.6
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BRANDING_VERSION=2026.2-u6
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1
# Sat, 26 Dec 2026 22:59:41 GMT
ENV ZIP_FILE=BonitaCommunity-2026.2-u6.zip
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip
# Sat, 26 Dec 2026 22:59:42 GMT
# ARGS: BONITA_VERSION=11.1.6 BRANDING_VERSION=2026.2-u6 BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1 BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN mkdir /opt/files # buildkit
# Sat, 26 Dec 2026 22:59:42 GMT
COPY files /opt/files # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
# ARGS: BONITA_VERSION=11.1.6 BRANDING_VERSION=2026.2-u6 BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1 BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then       echo "File already present in /opt/files";     else       curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip       && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -;     fi   && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/   && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita   && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION}   && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip   && mkdir -p /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/logs/   && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/   && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/conf/prograde   && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/   && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar   && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c -   && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar   && chown -R bonita:bonita /opt/bonita   && chmod go+w /opt/   && chmod -R +rX /opt   && chmod go+w /opt/bonita   && chmod 777 /opt/bonita/server/logs   && chmod 777 /opt/bonita/logs/   && chmod 777 /opt/bonita/server/temp   && chmod 777 /opt/bonita/server/work   && chmod -R go+w /opt/bonita/server/conf   && chmod -R go+w /opt/bonita/server/bin   && chmod -R go+w /opt/bonita/server/lib/bonita   && chmod -R go+w /opt/bonita/setup # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API_USERNAME=http-api
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API_PASSWORD=
# Sat, 26 Dec 2026 22:59:45 GMT
ENV MONITORING_USERNAME=monitoring
# Sat, 26 Dec 2026 22:59:45 GMT
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
# Sat, 26 Dec 2026 22:59:45 GMT
ENV JMX_REMOTE_ACCESS=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV REMOTE_IP_VALVE_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV PRO_GRADE=true
# Sat, 26 Dec 2026 22:59:45 GMT
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_FILES_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_MAX_DAYS=30
# Sat, 26 Dec 2026 22:59:45 GMT
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_MAX_THREADS=20
# Sat, 26 Dec 2026 22:59:45 GMT
COPY templates /opt/templates # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
EXPOSE map[8080/tcp:{} 9000/tcp:{}]
# Sat, 26 Dec 2026 22:59:45 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh" "/opt/files/startup.sh"]
# Sat, 26 Dec 2026 22:59:45 GMT
CMD ["/opt/bonita/server/bin/catalina.sh" "run"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb99678e5a4c511e3ce1704bb2dab11f55fdcb4884a6cb5f7f1d0331af55ebda`  
		Last Modified: Fri, 20 Nov 2026 17:43:54 GMT  
		Size: 19.5 MB (19454240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89406ef15e5060d1ed62be38f450c33ae6a7bee6e62288d1224878fb28ecee15`  
		Last Modified: Fri, 20 Nov 2026 17:43:55 GMT  
		Size: 53.4 MB (53385968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c3a5aabfc1c1e68cd531da3cbb8ebaaafc5555be34c42d4b28a6c8759d6f17b`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2db787ed6893691295d0621cc1eef284322e32579d35485522037222b0656ad6`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b5215e6a606bb5d4ce0e63167b76aacb4f4aa4dcab6b05141641b35946f80ed`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 1.6 MB (1596588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c99b797827835aa96397f8652ffaaee3f4c33d5c1e90ef06303069a60e135d48`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5bffb7e3a9b69128cc7708c4ae24df3db8e13d938dd87478a3abbefe7f646ea`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 946.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6b89d22e2f28d907dd3b170a41199020750f20db103c4d72f0d0e13763c223c`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e0471adff46614cc6ffe6d251bce39e905a7643d0fb45cbd42a31999ffad5e`  
		Last Modified: Sat, 26 Dec 2026 23:00:23 GMT  
		Size: 6.4 KB (6446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1854f5f1b66aa5dcfa53e8a1fb16830e03d297a5e36bbeca14ff84fe06792fc`  
		Last Modified: Sat, 26 Dec 2026 23:00:26 GMT  
		Size: 112.0 MB (112023621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d26689de4d725a40be975dc99475e62943a433e15aa68ebefaa21cc66c7c823d`  
		Last Modified: Sat, 26 Dec 2026 23:00:24 GMT  
		Size: 5.9 KB (5949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bonita:2026.2-u6` - unknown; unknown

```console
$ docker pull bonita@sha256:5dbbe589b625bc8199e6211bdf59be5f2bfe4a0cd5ae39d2986bd75c89a4dba0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 MB (1401887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0605adef0a2f0e2ae6be3a5b8b2b64e66bd0522bff0c0bd045637b7f01d7f81c`

```dockerfile
```

-	Layers:
	-	`sha256:e486ef26f2ce6a322c9f76b2c7a548ceab727d8eee8a60776c95ff3299e84c0f`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 1.4 MB (1370594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:630b0fafab5699d0eb632d3be6ff8cf79d2a4090cdea8430a445e8749ffa077a`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 31.3 KB (31293 bytes)  
		MIME: application/vnd.in-toto+json

## `bonita:latest`

```console
$ docker pull bonita@sha256:cf67e163c7e003a5be966f9230794e1b5614c43da412e9c716adbc0ce85cecf0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `bonita:latest` - linux; amd64

```console
$ docker pull bonita@sha256:f37f3e01f9b350b37cad41bed3769d0cd2c204e38da10d818ab9a25312a0e158
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.3 MB (190330256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b914bf57757778937bcf003f027e4662ac15d036f231fb84720584075b0e1b67`
-	Entrypoint: `["\/__cacert_entrypoint.sh","\/opt\/files\/startup.sh"]`
-	Default Command: `["\/opt\/bonita\/server\/bin\/catalina.sh","run"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 17:43:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 17:43:38 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 17:43:38 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 20 Nov 2026 17:43:42 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        aarch64)          ESUM='0236751150c82f1ef91be8cc32a36091a95e97650285fea848f2bb82311e5da7';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_alpine-linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='72835f41a468ae949fc058f8ec6a73d303ca3e5ea165621e08aacb36bb537bba';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_alpine-linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 20 Nov 2026 17:43:42 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Sat, 26 Dec 2026 22:59:41 GMT
LABEL maintainer=Bonitasoft Runtime team <rd.engine@bonitasoft.com>
# Sat, 26 Dec 2026 22:59:41 GMT
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
RUN mkdir /opt/custom-init.d/ # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
RUN addgroup -S -g 1000 bonita  && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita # buildkit
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_VERSION
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BRANDING_VERSION
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_SHA256
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BASE_URL
# Sat, 26 Dec 2026 22:59:41 GMT
ARG BONITA_URL
# Sat, 26 Dec 2026 22:59:41 GMT
ARG PROGRADE_VERSION=1.1.1
# Sat, 26 Dec 2026 22:59:41 GMT
ARG PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_VERSION=11.1.6
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BRANDING_VERSION=2026.2-u6
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1
# Sat, 26 Dec 2026 22:59:41 GMT
ENV ZIP_FILE=BonitaCommunity-2026.2-u6.zip
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat
# Sat, 26 Dec 2026 22:59:41 GMT
ENV BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip
# Sat, 26 Dec 2026 22:59:42 GMT
# ARGS: BONITA_VERSION=11.1.6 BRANDING_VERSION=2026.2-u6 BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1 BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN mkdir /opt/files # buildkit
# Sat, 26 Dec 2026 22:59:42 GMT
COPY files /opt/files # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
# ARGS: BONITA_VERSION=11.1.6 BRANDING_VERSION=2026.2-u6 BONITA_SHA256=343cd3fcf37d62b518dcbca15eb5a8255169369df39753e1488e224bd06725b1 BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.6/bundle-tomcat-11.1.6.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then       echo "File already present in /opt/files";     else       curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip       && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -;     fi   && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/   && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita   && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION}   && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip   && mkdir -p /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/logs/   && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/   && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/conf/prograde   && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/   && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar   && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c -   && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar   && chown -R bonita:bonita /opt/bonita   && chmod go+w /opt/   && chmod -R +rX /opt   && chmod go+w /opt/bonita   && chmod 777 /opt/bonita/server/logs   && chmod 777 /opt/bonita/logs/   && chmod 777 /opt/bonita/server/temp   && chmod 777 /opt/bonita/server/work   && chmod -R go+w /opt/bonita/server/conf   && chmod -R go+w /opt/bonita/server/bin   && chmod -R go+w /opt/bonita/server/lib/bonita   && chmod -R go+w /opt/bonita/setup # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API_USERNAME=http-api
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_API_PASSWORD=
# Sat, 26 Dec 2026 22:59:45 GMT
ENV MONITORING_USERNAME=monitoring
# Sat, 26 Dec 2026 22:59:45 GMT
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
# Sat, 26 Dec 2026 22:59:45 GMT
ENV JMX_REMOTE_ACCESS=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV REMOTE_IP_VALVE_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV PRO_GRADE=true
# Sat, 26 Dec 2026 22:59:45 GMT
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_FILES_ENABLED=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV ACCESSLOGS_MAX_DAYS=30
# Sat, 26 Dec 2026 22:59:45 GMT
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# Sat, 26 Dec 2026 22:59:45 GMT
ENV HTTP_MAX_THREADS=20
# Sat, 26 Dec 2026 22:59:45 GMT
COPY templates /opt/templates # buildkit
# Sat, 26 Dec 2026 22:59:45 GMT
EXPOSE map[8080/tcp:{} 9000/tcp:{}]
# Sat, 26 Dec 2026 22:59:45 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh" "/opt/files/startup.sh"]
# Sat, 26 Dec 2026 22:59:45 GMT
CMD ["/opt/bonita/server/bin/catalina.sh" "run"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb99678e5a4c511e3ce1704bb2dab11f55fdcb4884a6cb5f7f1d0331af55ebda`  
		Last Modified: Fri, 20 Nov 2026 17:43:54 GMT  
		Size: 19.5 MB (19454240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89406ef15e5060d1ed62be38f450c33ae6a7bee6e62288d1224878fb28ecee15`  
		Last Modified: Fri, 20 Nov 2026 17:43:55 GMT  
		Size: 53.4 MB (53385968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c3a5aabfc1c1e68cd531da3cbb8ebaaafc5555be34c42d4b28a6c8759d6f17b`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2db787ed6893691295d0621cc1eef284322e32579d35485522037222b0656ad6`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b5215e6a606bb5d4ce0e63167b76aacb4f4aa4dcab6b05141641b35946f80ed`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 1.6 MB (1596588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c99b797827835aa96397f8652ffaaee3f4c33d5c1e90ef06303069a60e135d48`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5bffb7e3a9b69128cc7708c4ae24df3db8e13d938dd87478a3abbefe7f646ea`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 946.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6b89d22e2f28d907dd3b170a41199020750f20db103c4d72f0d0e13763c223c`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60e0471adff46614cc6ffe6d251bce39e905a7643d0fb45cbd42a31999ffad5e`  
		Last Modified: Sat, 26 Dec 2026 23:00:23 GMT  
		Size: 6.4 KB (6446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1854f5f1b66aa5dcfa53e8a1fb16830e03d297a5e36bbeca14ff84fe06792fc`  
		Last Modified: Sat, 26 Dec 2026 23:00:26 GMT  
		Size: 112.0 MB (112023621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d26689de4d725a40be975dc99475e62943a433e15aa68ebefaa21cc66c7c823d`  
		Last Modified: Sat, 26 Dec 2026 23:00:24 GMT  
		Size: 5.9 KB (5949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bonita:latest` - unknown; unknown

```console
$ docker pull bonita@sha256:5dbbe589b625bc8199e6211bdf59be5f2bfe4a0cd5ae39d2986bd75c89a4dba0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 MB (1401887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0605adef0a2f0e2ae6be3a5b8b2b64e66bd0522bff0c0bd045637b7f01d7f81c`

```dockerfile
```

-	Layers:
	-	`sha256:e486ef26f2ce6a322c9f76b2c7a548ceab727d8eee8a60776c95ff3299e84c0f`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 1.4 MB (1370594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:630b0fafab5699d0eb632d3be6ff8cf79d2a4090cdea8430a445e8749ffa077a`  
		Last Modified: Sat, 26 Dec 2026 23:00:22 GMT  
		Size: 31.3 KB (31293 bytes)  
		MIME: application/vnd.in-toto+json
