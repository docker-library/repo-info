<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `bonita`

-	[`bonita:11.1`](#bonita111)
-	[`bonita:11.1.5`](#bonita1115)
-	[`bonita:2026.2`](#bonita20262)
-	[`bonita:2026.2-u5`](#bonita20262-u5)
-	[`bonita:latest`](#bonitalatest)

## `bonita:11.1`

```console
$ docker pull bonita@sha256:f04f8ec13ac64bacedde4714ce9cf40fbca9c4944d95ba7d5bca87b7b66a61a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `bonita:11.1` - linux; amd64

```console
$ docker pull bonita@sha256:07da9d63446424ba54dc5584636ee0bb2c7430b44a8667a5293b620931bd01e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.1 MB (190143145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54de319dd6326d51b9a71f95fbb7ffd15f3afc2f251873b98fd0f0706d180e3b`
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
# Fri, 04 Dec 2026 23:04:49 GMT
LABEL maintainer=Bonitasoft Runtime team <rd.engine@bonitasoft.com>
# Fri, 04 Dec 2026 23:04:49 GMT
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
RUN mkdir /opt/custom-init.d/ # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
RUN addgroup -S -g 1000 bonita  && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_VERSION
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BRANDING_VERSION
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_SHA256
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BASE_URL
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_URL
# Fri, 04 Dec 2026 23:04:49 GMT
ARG PROGRADE_VERSION=1.1.1
# Fri, 04 Dec 2026 23:04:49 GMT
ARG PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_VERSION=11.1.5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BRANDING_VERSION=2026.2-u5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf
# Fri, 04 Dec 2026 23:04:49 GMT
ENV ZIP_FILE=BonitaCommunity-2026.2-u5.zip
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip
# Fri, 04 Dec 2026 23:04:49 GMT
# ARGS: BONITA_VERSION=11.1.5 BRANDING_VERSION=2026.2-u5 BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN mkdir /opt/files # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
COPY files /opt/files # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
# ARGS: BONITA_VERSION=11.1.5 BRANDING_VERSION=2026.2-u5 BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then       echo "File already present in /opt/files";     else       curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip       && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -;     fi   && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/   && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita   && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION}   && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip   && mkdir -p /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/logs/   && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/   && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/conf/prograde   && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/   && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar   && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c -   && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar   && chown -R bonita:bonita /opt/bonita   && chmod go+w /opt/   && chmod -R +rX /opt   && chmod go+w /opt/bonita   && chmod 777 /opt/bonita/server/logs   && chmod 777 /opt/bonita/logs/   && chmod 777 /opt/bonita/server/temp   && chmod 777 /opt/bonita/server/work   && chmod -R go+w /opt/bonita/server/conf   && chmod -R go+w /opt/bonita/server/bin   && chmod -R go+w /opt/bonita/server/lib/bonita   && chmod -R go+w /opt/bonita/setup # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API_USERNAME=http-api
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API_PASSWORD=
# Fri, 04 Dec 2026 23:04:56 GMT
ENV MONITORING_USERNAME=monitoring
# Fri, 04 Dec 2026 23:04:56 GMT
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
# Fri, 04 Dec 2026 23:04:56 GMT
ENV JMX_REMOTE_ACCESS=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV REMOTE_IP_VALVE_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV PRO_GRADE=true
# Fri, 04 Dec 2026 23:04:56 GMT
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_FILES_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_MAX_DAYS=30
# Fri, 04 Dec 2026 23:04:56 GMT
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_MAX_THREADS=20
# Fri, 04 Dec 2026 23:04:56 GMT
COPY templates /opt/templates # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
EXPOSE map[8080/tcp:{} 9000/tcp:{}]
# Fri, 04 Dec 2026 23:04:56 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh" "/opt/files/startup.sh"]
# Fri, 04 Dec 2026 23:04:56 GMT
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
	-	`sha256:7b096955181b789e7a453d41dfcba24e41451270640570386145d3446fbc697f`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 1.6 MB (1596586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2268917e5039ace2651f3ee0fd9b3838f0a9c05b75dd34145eaf32c44a9e5e3b`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:120b434a468866d60d1ff8a8bf58fbd8146d218149526d07268385b6e860b44e`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dbd34550ce58fddb509f2592e00d12eb567cb05df00ed6df38556864a3533bc`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0968ba798345c26d57f92d5fedaa99eabad22bddd58a469f659c4ae7a075d018`  
		Last Modified: Fri, 04 Dec 2026 23:05:07 GMT  
		Size: 6.4 KB (6447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0f8dee4580a087c5155c27cb49187d89b5f070488423d96aea2acf012263b07`  
		Last Modified: Fri, 04 Dec 2026 23:05:09 GMT  
		Size: 111.8 MB (111836510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:baa4789f855e3d21ad837da0ee294e53fe400bea1af2c6140af40dae43fb217e`  
		Last Modified: Fri, 04 Dec 2026 23:05:07 GMT  
		Size: 6.0 KB (5951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bonita:11.1` - unknown; unknown

```console
$ docker pull bonita@sha256:5fd862674026a8e6a7bd3ee4f896ced0eb54f1ea1f757410f41db41ed21a8338
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1230070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ccb182cb4d50acd75139738c8aaf95e2176add8f52f0db4ce366ed9334ec3c`

```dockerfile
```

-	Layers:
	-	`sha256:e147a16a03c4a5ba8d1846549e6ac2208b26906f705d4287c547ade526afebfd`  
		Last Modified: Fri, 04 Dec 2026 23:05:05 GMT  
		Size: 1.2 MB (1198777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f560a497aa3345bf553074d53f9fa4a60d257882b5f001ff8f61b6b94af1b14`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 31.3 KB (31293 bytes)  
		MIME: application/vnd.in-toto+json

## `bonita:11.1.5`

```console
$ docker pull bonita@sha256:f04f8ec13ac64bacedde4714ce9cf40fbca9c4944d95ba7d5bca87b7b66a61a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `bonita:11.1.5` - linux; amd64

```console
$ docker pull bonita@sha256:07da9d63446424ba54dc5584636ee0bb2c7430b44a8667a5293b620931bd01e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.1 MB (190143145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54de319dd6326d51b9a71f95fbb7ffd15f3afc2f251873b98fd0f0706d180e3b`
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
# Fri, 04 Dec 2026 23:04:49 GMT
LABEL maintainer=Bonitasoft Runtime team <rd.engine@bonitasoft.com>
# Fri, 04 Dec 2026 23:04:49 GMT
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
RUN mkdir /opt/custom-init.d/ # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
RUN addgroup -S -g 1000 bonita  && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_VERSION
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BRANDING_VERSION
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_SHA256
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BASE_URL
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_URL
# Fri, 04 Dec 2026 23:04:49 GMT
ARG PROGRADE_VERSION=1.1.1
# Fri, 04 Dec 2026 23:04:49 GMT
ARG PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_VERSION=11.1.5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BRANDING_VERSION=2026.2-u5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf
# Fri, 04 Dec 2026 23:04:49 GMT
ENV ZIP_FILE=BonitaCommunity-2026.2-u5.zip
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip
# Fri, 04 Dec 2026 23:04:49 GMT
# ARGS: BONITA_VERSION=11.1.5 BRANDING_VERSION=2026.2-u5 BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN mkdir /opt/files # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
COPY files /opt/files # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
# ARGS: BONITA_VERSION=11.1.5 BRANDING_VERSION=2026.2-u5 BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then       echo "File already present in /opt/files";     else       curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip       && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -;     fi   && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/   && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita   && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION}   && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip   && mkdir -p /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/logs/   && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/   && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/conf/prograde   && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/   && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar   && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c -   && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar   && chown -R bonita:bonita /opt/bonita   && chmod go+w /opt/   && chmod -R +rX /opt   && chmod go+w /opt/bonita   && chmod 777 /opt/bonita/server/logs   && chmod 777 /opt/bonita/logs/   && chmod 777 /opt/bonita/server/temp   && chmod 777 /opt/bonita/server/work   && chmod -R go+w /opt/bonita/server/conf   && chmod -R go+w /opt/bonita/server/bin   && chmod -R go+w /opt/bonita/server/lib/bonita   && chmod -R go+w /opt/bonita/setup # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API_USERNAME=http-api
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API_PASSWORD=
# Fri, 04 Dec 2026 23:04:56 GMT
ENV MONITORING_USERNAME=monitoring
# Fri, 04 Dec 2026 23:04:56 GMT
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
# Fri, 04 Dec 2026 23:04:56 GMT
ENV JMX_REMOTE_ACCESS=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV REMOTE_IP_VALVE_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV PRO_GRADE=true
# Fri, 04 Dec 2026 23:04:56 GMT
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_FILES_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_MAX_DAYS=30
# Fri, 04 Dec 2026 23:04:56 GMT
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_MAX_THREADS=20
# Fri, 04 Dec 2026 23:04:56 GMT
COPY templates /opt/templates # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
EXPOSE map[8080/tcp:{} 9000/tcp:{}]
# Fri, 04 Dec 2026 23:04:56 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh" "/opt/files/startup.sh"]
# Fri, 04 Dec 2026 23:04:56 GMT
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
	-	`sha256:7b096955181b789e7a453d41dfcba24e41451270640570386145d3446fbc697f`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 1.6 MB (1596586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2268917e5039ace2651f3ee0fd9b3838f0a9c05b75dd34145eaf32c44a9e5e3b`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:120b434a468866d60d1ff8a8bf58fbd8146d218149526d07268385b6e860b44e`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dbd34550ce58fddb509f2592e00d12eb567cb05df00ed6df38556864a3533bc`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0968ba798345c26d57f92d5fedaa99eabad22bddd58a469f659c4ae7a075d018`  
		Last Modified: Fri, 04 Dec 2026 23:05:07 GMT  
		Size: 6.4 KB (6447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0f8dee4580a087c5155c27cb49187d89b5f070488423d96aea2acf012263b07`  
		Last Modified: Fri, 04 Dec 2026 23:05:09 GMT  
		Size: 111.8 MB (111836510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:baa4789f855e3d21ad837da0ee294e53fe400bea1af2c6140af40dae43fb217e`  
		Last Modified: Fri, 04 Dec 2026 23:05:07 GMT  
		Size: 6.0 KB (5951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bonita:11.1.5` - unknown; unknown

```console
$ docker pull bonita@sha256:5fd862674026a8e6a7bd3ee4f896ced0eb54f1ea1f757410f41db41ed21a8338
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1230070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ccb182cb4d50acd75139738c8aaf95e2176add8f52f0db4ce366ed9334ec3c`

```dockerfile
```

-	Layers:
	-	`sha256:e147a16a03c4a5ba8d1846549e6ac2208b26906f705d4287c547ade526afebfd`  
		Last Modified: Fri, 04 Dec 2026 23:05:05 GMT  
		Size: 1.2 MB (1198777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f560a497aa3345bf553074d53f9fa4a60d257882b5f001ff8f61b6b94af1b14`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 31.3 KB (31293 bytes)  
		MIME: application/vnd.in-toto+json

## `bonita:2026.2`

```console
$ docker pull bonita@sha256:f04f8ec13ac64bacedde4714ce9cf40fbca9c4944d95ba7d5bca87b7b66a61a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `bonita:2026.2` - linux; amd64

```console
$ docker pull bonita@sha256:07da9d63446424ba54dc5584636ee0bb2c7430b44a8667a5293b620931bd01e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.1 MB (190143145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54de319dd6326d51b9a71f95fbb7ffd15f3afc2f251873b98fd0f0706d180e3b`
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
# Fri, 04 Dec 2026 23:04:49 GMT
LABEL maintainer=Bonitasoft Runtime team <rd.engine@bonitasoft.com>
# Fri, 04 Dec 2026 23:04:49 GMT
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
RUN mkdir /opt/custom-init.d/ # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
RUN addgroup -S -g 1000 bonita  && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_VERSION
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BRANDING_VERSION
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_SHA256
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BASE_URL
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_URL
# Fri, 04 Dec 2026 23:04:49 GMT
ARG PROGRADE_VERSION=1.1.1
# Fri, 04 Dec 2026 23:04:49 GMT
ARG PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_VERSION=11.1.5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BRANDING_VERSION=2026.2-u5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf
# Fri, 04 Dec 2026 23:04:49 GMT
ENV ZIP_FILE=BonitaCommunity-2026.2-u5.zip
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip
# Fri, 04 Dec 2026 23:04:49 GMT
# ARGS: BONITA_VERSION=11.1.5 BRANDING_VERSION=2026.2-u5 BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN mkdir /opt/files # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
COPY files /opt/files # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
# ARGS: BONITA_VERSION=11.1.5 BRANDING_VERSION=2026.2-u5 BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then       echo "File already present in /opt/files";     else       curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip       && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -;     fi   && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/   && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita   && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION}   && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip   && mkdir -p /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/logs/   && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/   && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/conf/prograde   && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/   && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar   && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c -   && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar   && chown -R bonita:bonita /opt/bonita   && chmod go+w /opt/   && chmod -R +rX /opt   && chmod go+w /opt/bonita   && chmod 777 /opt/bonita/server/logs   && chmod 777 /opt/bonita/logs/   && chmod 777 /opt/bonita/server/temp   && chmod 777 /opt/bonita/server/work   && chmod -R go+w /opt/bonita/server/conf   && chmod -R go+w /opt/bonita/server/bin   && chmod -R go+w /opt/bonita/server/lib/bonita   && chmod -R go+w /opt/bonita/setup # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API_USERNAME=http-api
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API_PASSWORD=
# Fri, 04 Dec 2026 23:04:56 GMT
ENV MONITORING_USERNAME=monitoring
# Fri, 04 Dec 2026 23:04:56 GMT
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
# Fri, 04 Dec 2026 23:04:56 GMT
ENV JMX_REMOTE_ACCESS=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV REMOTE_IP_VALVE_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV PRO_GRADE=true
# Fri, 04 Dec 2026 23:04:56 GMT
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_FILES_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_MAX_DAYS=30
# Fri, 04 Dec 2026 23:04:56 GMT
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_MAX_THREADS=20
# Fri, 04 Dec 2026 23:04:56 GMT
COPY templates /opt/templates # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
EXPOSE map[8080/tcp:{} 9000/tcp:{}]
# Fri, 04 Dec 2026 23:04:56 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh" "/opt/files/startup.sh"]
# Fri, 04 Dec 2026 23:04:56 GMT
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
	-	`sha256:7b096955181b789e7a453d41dfcba24e41451270640570386145d3446fbc697f`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 1.6 MB (1596586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2268917e5039ace2651f3ee0fd9b3838f0a9c05b75dd34145eaf32c44a9e5e3b`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:120b434a468866d60d1ff8a8bf58fbd8146d218149526d07268385b6e860b44e`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dbd34550ce58fddb509f2592e00d12eb567cb05df00ed6df38556864a3533bc`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0968ba798345c26d57f92d5fedaa99eabad22bddd58a469f659c4ae7a075d018`  
		Last Modified: Fri, 04 Dec 2026 23:05:07 GMT  
		Size: 6.4 KB (6447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0f8dee4580a087c5155c27cb49187d89b5f070488423d96aea2acf012263b07`  
		Last Modified: Fri, 04 Dec 2026 23:05:09 GMT  
		Size: 111.8 MB (111836510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:baa4789f855e3d21ad837da0ee294e53fe400bea1af2c6140af40dae43fb217e`  
		Last Modified: Fri, 04 Dec 2026 23:05:07 GMT  
		Size: 6.0 KB (5951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bonita:2026.2` - unknown; unknown

```console
$ docker pull bonita@sha256:5fd862674026a8e6a7bd3ee4f896ced0eb54f1ea1f757410f41db41ed21a8338
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1230070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ccb182cb4d50acd75139738c8aaf95e2176add8f52f0db4ce366ed9334ec3c`

```dockerfile
```

-	Layers:
	-	`sha256:e147a16a03c4a5ba8d1846549e6ac2208b26906f705d4287c547ade526afebfd`  
		Last Modified: Fri, 04 Dec 2026 23:05:05 GMT  
		Size: 1.2 MB (1198777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f560a497aa3345bf553074d53f9fa4a60d257882b5f001ff8f61b6b94af1b14`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 31.3 KB (31293 bytes)  
		MIME: application/vnd.in-toto+json

## `bonita:2026.2-u5`

```console
$ docker pull bonita@sha256:f04f8ec13ac64bacedde4714ce9cf40fbca9c4944d95ba7d5bca87b7b66a61a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `bonita:2026.2-u5` - linux; amd64

```console
$ docker pull bonita@sha256:07da9d63446424ba54dc5584636ee0bb2c7430b44a8667a5293b620931bd01e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.1 MB (190143145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54de319dd6326d51b9a71f95fbb7ffd15f3afc2f251873b98fd0f0706d180e3b`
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
# Fri, 04 Dec 2026 23:04:49 GMT
LABEL maintainer=Bonitasoft Runtime team <rd.engine@bonitasoft.com>
# Fri, 04 Dec 2026 23:04:49 GMT
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
RUN mkdir /opt/custom-init.d/ # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
RUN addgroup -S -g 1000 bonita  && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_VERSION
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BRANDING_VERSION
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_SHA256
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BASE_URL
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_URL
# Fri, 04 Dec 2026 23:04:49 GMT
ARG PROGRADE_VERSION=1.1.1
# Fri, 04 Dec 2026 23:04:49 GMT
ARG PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_VERSION=11.1.5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BRANDING_VERSION=2026.2-u5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf
# Fri, 04 Dec 2026 23:04:49 GMT
ENV ZIP_FILE=BonitaCommunity-2026.2-u5.zip
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip
# Fri, 04 Dec 2026 23:04:49 GMT
# ARGS: BONITA_VERSION=11.1.5 BRANDING_VERSION=2026.2-u5 BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN mkdir /opt/files # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
COPY files /opt/files # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
# ARGS: BONITA_VERSION=11.1.5 BRANDING_VERSION=2026.2-u5 BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then       echo "File already present in /opt/files";     else       curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip       && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -;     fi   && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/   && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita   && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION}   && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip   && mkdir -p /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/logs/   && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/   && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/conf/prograde   && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/   && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar   && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c -   && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar   && chown -R bonita:bonita /opt/bonita   && chmod go+w /opt/   && chmod -R +rX /opt   && chmod go+w /opt/bonita   && chmod 777 /opt/bonita/server/logs   && chmod 777 /opt/bonita/logs/   && chmod 777 /opt/bonita/server/temp   && chmod 777 /opt/bonita/server/work   && chmod -R go+w /opt/bonita/server/conf   && chmod -R go+w /opt/bonita/server/bin   && chmod -R go+w /opt/bonita/server/lib/bonita   && chmod -R go+w /opt/bonita/setup # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API_USERNAME=http-api
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API_PASSWORD=
# Fri, 04 Dec 2026 23:04:56 GMT
ENV MONITORING_USERNAME=monitoring
# Fri, 04 Dec 2026 23:04:56 GMT
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
# Fri, 04 Dec 2026 23:04:56 GMT
ENV JMX_REMOTE_ACCESS=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV REMOTE_IP_VALVE_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV PRO_GRADE=true
# Fri, 04 Dec 2026 23:04:56 GMT
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_FILES_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_MAX_DAYS=30
# Fri, 04 Dec 2026 23:04:56 GMT
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_MAX_THREADS=20
# Fri, 04 Dec 2026 23:04:56 GMT
COPY templates /opt/templates # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
EXPOSE map[8080/tcp:{} 9000/tcp:{}]
# Fri, 04 Dec 2026 23:04:56 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh" "/opt/files/startup.sh"]
# Fri, 04 Dec 2026 23:04:56 GMT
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
	-	`sha256:7b096955181b789e7a453d41dfcba24e41451270640570386145d3446fbc697f`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 1.6 MB (1596586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2268917e5039ace2651f3ee0fd9b3838f0a9c05b75dd34145eaf32c44a9e5e3b`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:120b434a468866d60d1ff8a8bf58fbd8146d218149526d07268385b6e860b44e`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dbd34550ce58fddb509f2592e00d12eb567cb05df00ed6df38556864a3533bc`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0968ba798345c26d57f92d5fedaa99eabad22bddd58a469f659c4ae7a075d018`  
		Last Modified: Fri, 04 Dec 2026 23:05:07 GMT  
		Size: 6.4 KB (6447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0f8dee4580a087c5155c27cb49187d89b5f070488423d96aea2acf012263b07`  
		Last Modified: Fri, 04 Dec 2026 23:05:09 GMT  
		Size: 111.8 MB (111836510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:baa4789f855e3d21ad837da0ee294e53fe400bea1af2c6140af40dae43fb217e`  
		Last Modified: Fri, 04 Dec 2026 23:05:07 GMT  
		Size: 6.0 KB (5951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bonita:2026.2-u5` - unknown; unknown

```console
$ docker pull bonita@sha256:5fd862674026a8e6a7bd3ee4f896ced0eb54f1ea1f757410f41db41ed21a8338
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1230070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ccb182cb4d50acd75139738c8aaf95e2176add8f52f0db4ce366ed9334ec3c`

```dockerfile
```

-	Layers:
	-	`sha256:e147a16a03c4a5ba8d1846549e6ac2208b26906f705d4287c547ade526afebfd`  
		Last Modified: Fri, 04 Dec 2026 23:05:05 GMT  
		Size: 1.2 MB (1198777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f560a497aa3345bf553074d53f9fa4a60d257882b5f001ff8f61b6b94af1b14`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 31.3 KB (31293 bytes)  
		MIME: application/vnd.in-toto+json

## `bonita:latest`

```console
$ docker pull bonita@sha256:f04f8ec13ac64bacedde4714ce9cf40fbca9c4944d95ba7d5bca87b7b66a61a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `bonita:latest` - linux; amd64

```console
$ docker pull bonita@sha256:07da9d63446424ba54dc5584636ee0bb2c7430b44a8667a5293b620931bd01e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.1 MB (190143145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54de319dd6326d51b9a71f95fbb7ffd15f3afc2f251873b98fd0f0706d180e3b`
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
# Fri, 04 Dec 2026 23:04:49 GMT
LABEL maintainer=Bonitasoft Runtime team <rd.engine@bonitasoft.com>
# Fri, 04 Dec 2026 23:04:49 GMT
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
RUN mkdir /opt/custom-init.d/ # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
RUN addgroup -S -g 1000 bonita  && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_VERSION
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BRANDING_VERSION
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_SHA256
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BASE_URL
# Fri, 04 Dec 2026 23:04:49 GMT
ARG BONITA_URL
# Fri, 04 Dec 2026 23:04:49 GMT
ARG PROGRADE_VERSION=1.1.1
# Fri, 04 Dec 2026 23:04:49 GMT
ARG PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_VERSION=11.1.5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BRANDING_VERSION=2026.2-u5
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf
# Fri, 04 Dec 2026 23:04:49 GMT
ENV ZIP_FILE=BonitaCommunity-2026.2-u5.zip
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat
# Fri, 04 Dec 2026 23:04:49 GMT
ENV BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip
# Fri, 04 Dec 2026 23:04:49 GMT
# ARGS: BONITA_VERSION=11.1.5 BRANDING_VERSION=2026.2-u5 BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN mkdir /opt/files # buildkit
# Fri, 04 Dec 2026 23:04:49 GMT
COPY files /opt/files # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
# ARGS: BONITA_VERSION=11.1.5 BRANDING_VERSION=2026.2-u5 BONITA_SHA256=11e18563753b236ae3d179c250c0451542ec52bf28157430a8f3dfb18939dabf BASE_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat BONITA_URL=https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat/11.1.5/bundle-tomcat-11.1.5.zip PROGRADE_VERSION=1.1.1 PROGRADE_JAR_SHA1=300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5
RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then       echo "File already present in /opt/files";     else       curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip       && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -;     fi   && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/   && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita   && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION}   && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip   && mkdir -p /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/logs/   && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/   && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/   && mkdir -p /opt/bonita/conf/prograde   && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/   && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar   && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c -   && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar   && chown -R bonita:bonita /opt/bonita   && chmod go+w /opt/   && chmod -R +rX /opt   && chmod go+w /opt/bonita   && chmod 777 /opt/bonita/server/logs   && chmod 777 /opt/bonita/logs/   && chmod 777 /opt/bonita/server/temp   && chmod 777 /opt/bonita/server/work   && chmod -R go+w /opt/bonita/server/conf   && chmod -R go+w /opt/bonita/server/bin   && chmod -R go+w /opt/bonita/server/lib/bonita   && chmod -R go+w /opt/bonita/setup # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API_USERNAME=http-api
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_API_PASSWORD=
# Fri, 04 Dec 2026 23:04:56 GMT
ENV MONITORING_USERNAME=monitoring
# Fri, 04 Dec 2026 23:04:56 GMT
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
# Fri, 04 Dec 2026 23:04:56 GMT
ENV JMX_REMOTE_ACCESS=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV REMOTE_IP_VALVE_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV PRO_GRADE=true
# Fri, 04 Dec 2026 23:04:56 GMT
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_FILES_ENABLED=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV ACCESSLOGS_MAX_DAYS=30
# Fri, 04 Dec 2026 23:04:56 GMT
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# Fri, 04 Dec 2026 23:04:56 GMT
ENV HTTP_MAX_THREADS=20
# Fri, 04 Dec 2026 23:04:56 GMT
COPY templates /opt/templates # buildkit
# Fri, 04 Dec 2026 23:04:56 GMT
EXPOSE map[8080/tcp:{} 9000/tcp:{}]
# Fri, 04 Dec 2026 23:04:56 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh" "/opt/files/startup.sh"]
# Fri, 04 Dec 2026 23:04:56 GMT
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
	-	`sha256:7b096955181b789e7a453d41dfcba24e41451270640570386145d3446fbc697f`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 1.6 MB (1596586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2268917e5039ace2651f3ee0fd9b3838f0a9c05b75dd34145eaf32c44a9e5e3b`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:120b434a468866d60d1ff8a8bf58fbd8146d218149526d07268385b6e860b44e`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dbd34550ce58fddb509f2592e00d12eb567cb05df00ed6df38556864a3533bc`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0968ba798345c26d57f92d5fedaa99eabad22bddd58a469f659c4ae7a075d018`  
		Last Modified: Fri, 04 Dec 2026 23:05:07 GMT  
		Size: 6.4 KB (6447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0f8dee4580a087c5155c27cb49187d89b5f070488423d96aea2acf012263b07`  
		Last Modified: Fri, 04 Dec 2026 23:05:09 GMT  
		Size: 111.8 MB (111836510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:baa4789f855e3d21ad837da0ee294e53fe400bea1af2c6140af40dae43fb217e`  
		Last Modified: Fri, 04 Dec 2026 23:05:07 GMT  
		Size: 6.0 KB (5951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bonita:latest` - unknown; unknown

```console
$ docker pull bonita@sha256:5fd862674026a8e6a7bd3ee4f896ced0eb54f1ea1f757410f41db41ed21a8338
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1230070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9ccb182cb4d50acd75139738c8aaf95e2176add8f52f0db4ce366ed9334ec3c`

```dockerfile
```

-	Layers:
	-	`sha256:e147a16a03c4a5ba8d1846549e6ac2208b26906f705d4287c547ade526afebfd`  
		Last Modified: Fri, 04 Dec 2026 23:05:05 GMT  
		Size: 1.2 MB (1198777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f560a497aa3345bf553074d53f9fa4a60d257882b5f001ff8f61b6b94af1b14`  
		Last Modified: Fri, 04 Dec 2026 23:05:06 GMT  
		Size: 31.3 KB (31293 bytes)  
		MIME: application/vnd.in-toto+json
