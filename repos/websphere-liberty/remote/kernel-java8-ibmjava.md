## `websphere-liberty:kernel-java8-ibmjava`

```console
$ docker pull websphere-liberty@sha256:5d3f6898e12a26cbb67845bca6e9fb09c418118a76544cb0d8c4a5d81ae1b855
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `websphere-liberty:kernel-java8-ibmjava` - linux; amd64

```console
$ docker pull websphere-liberty@sha256:6ff622f4be45cb91ba89eaa35c29e6ad1a85bd65f4cc971ac5bd20ed5265874a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.3 MB (192291132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9629c52642c7e361e0847d014c05a230e27101e7af679ab032518bf482674342`
-	Entrypoint: `["\/opt\/ibm\/helpers\/runtime\/docker-server.sh"]`
-	Default Command: `["\/opt\/ibm\/wlp\/bin\/server","run","defaultServer"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:42:27 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Wed, 16 Dec 2026 02:42:27 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:42:27 GMT
ENV JAVA_VERSION=8.0.8.76
# Wed, 16 Dec 2026 02:43:06 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='56d2942dc8d525ffb5ecf41a2e0994ea025b8b1c9ca200f636e19821b4d80368';          YML_FILE='8.0/jre/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='b3cbd250bbd5c5224bec54cf1e2d7b480456039a434b17aa1ba057a21802f9d6';          YML_FILE='8.0/jre/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='bc7441950030c7d4fc1045a6cc464a179e365990f8b8b293b7a0b936497563bc';          YML_FILE='8.0/jre/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Wed, 16 Dec 2026 02:43:06 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
# Wed, 16 Dec 2026 04:08:28 GMT
USER root
# Wed, 16 Dec 2026 04:08:28 GMT
ARG VERBOSE=false
# Wed, 16 Dec 2026 04:08:28 GMT
ARG OPENJ9_SCC=true
# Wed, 16 Dec 2026 04:08:28 GMT
ARG LIBERTY_VERSION=26.0.0.11
# Wed, 16 Dec 2026 04:08:28 GMT
ARG LIBERTY_BUILD_LABEL=cl261120261020-2242
# Wed, 16 Dec 2026 04:08:28 GMT
ARG LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2
# Wed, 16 Dec 2026 04:08:28 GMT
LABEL org.opencontainers.image.authors=Leo Christy Jesuraj, Thomas Watson, Wendy Raschke, Michal Broz org.opencontainers.image.vendor=IBM org.opencontainers.image.url=https://github.com/WASdev/ci.docker org.opencontainers.image.documentation=https://www.ibm.com/support/knowledgecenter/SSAW57_liberty/com.ibm.websphere.wlp.nd.multiplatform.doc/ae/cwlp_about.html org.opencontainers.image.version=26.0.0.11 org.opencontainers.image.revision=cl261120261020-2242 org.opencontainers.image.description=This image contains the WebSphere Liberty runtime with IBM Semeru Runtime Open Edition OpenJDK with OpenJ9 and Ubuntu as the base OS.  For more information on this image please see https://ibm.biz/wl-app-image-template org.opencontainers.image.title=IBM WebSphere Liberty liberty.version=26.0.0.11 com.ibm.websphere.liberty.version=26.0.0.11
# Wed, 16 Dec 2026 04:08:28 GMT
ENV PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/ibm/wlp/bin:/opt/ibm/helpers/build:/opt/ibm/helpers/runtime
# Wed, 16 Dec 2026 04:08:28 GMT
LABEL ProductID=fbf6a96d49214c0abc6a3bc5da6e48cd ProductName=WebSphere Application Server Liberty ProductVersion=26.0.0.11 BuildLabel=cl261120261020-2242
# Wed, 16 Dec 2026 04:08:28 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2
RUN set -eux;     apt-get update;     apt-get install -y curl;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_aarch64';          DUMB_INIT_SHA256=b7d648f97154a99c539b63c55979cd29f005f88430fb383007fe3458340b795e;          ;;        amd64|x86_64)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_x86_64';          DUMB_INIT_SHA256=e874b55f3279ca41415d290c512a7ba9d08f98041b28ae7c2acb19a545f1c4df;          ;;        ppc64el|ppc64le)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_ppc64le';          DUMB_INIT_SHA256=3d15e80e29f0f4fa1fc686b00613a2220bc37e83a35283d4b4cca1fbd0a5609f;          ;;        s390x)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_s390x';          DUMB_INIT_SHA256=47e4601b152fc6dcb1891e66c30ecc62a2939fd7ffd1515a7c30f281cfec53b7;          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /usr/bin/dumb-init ${DUMB_INIT_URL};     echo "${DUMB_INIT_SHA256} */usr/bin/dumb-init" | sha256sum -c -;     chmod +x /usr/bin/dumb-init;     apt-get purge --auto-remove -y curl;     rm -rf /var/lib/apt/lists/*; # buildkit
# Wed, 16 Dec 2026 04:08:28 GMT
ARG LIBERTY_URL
# Wed, 16 Dec 2026 04:08:28 GMT
ARG DOWNLOAD_OPTIONS=
# Wed, 16 Dec 2026 04:08:45 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN apt-get update     && apt-get install -y --no-install-recommends unzip wget openssl     && rm -rf /var/lib/apt/lists/*     && mkdir -p /licenses/     && useradd -u 1001 -r -g 0 -s /usr/sbin/nologin default     && LIBERTY_URL=${LIBERTY_URL:-$(wget -q -O - https://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/wasdev/downloads/wlp/index.yml | grep -E "^\s*kernel:.*${LIBERTY_VERSION}\.zip" | sed -n 's/\s*kernel:\s//p' | tr -d '\r' )}      && wget $DOWNLOAD_OPTIONS $LIBERTY_URL -U UA-IBM-WebSphere-Liberty-Docker -O /tmp/wlp.zip     && echo "$LIBERTY_SHA  /tmp/wlp.zip" > /tmp/wlp.zip.sha1     && sha1sum -c /tmp/wlp.zip.sha1     && unzip -q /tmp/wlp.zip -d /opt/ibm     && rm /tmp/wlp.zip     && chown -R 1001:0 /opt/ibm/wlp     && chmod -R g+rw /opt/ibm/wlp     && cp -a /opt/ibm/wlp/lafiles/. /licenses/     && apt-get purge --auto-remove -y unzip     && apt-get purge --auto-remove -y wget     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:08:45 GMT
ENV LOG_DIR=/liberty/logs WLP_OUTPUT_DIR=/opt/ibm/wlp/output OPENJ9_SCC=true ENABLE_HTTP_PORT=true
# Wed, 16 Dec 2026 04:08:45 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN /opt/ibm/wlp/bin/server create     && rm -rf $WLP_OUTPUT_DIR/.classCache /output/workarea     && rm -rf /opt/ibm/wlp/usr/servers/defaultServer/server.env # buildkit
# Wed, 16 Dec 2026 04:08:45 GMT
COPY NOTICES /opt/ibm/NOTICES # buildkit
# Wed, 16 Dec 2026 04:08:45 GMT
COPY helpers-common/ /opt/ibm/helpers/ # buildkit
# Wed, 16 Dec 2026 04:08:45 GMT
COPY fixes/ /opt/ibm/fixes/ # buildkit
# Wed, 16 Dec 2026 04:08:45 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN mkdir /logs     && chown -R 1001:0 /logs     && chmod -R g+rw /logs     && mkdir /etc/wlp     && mkdir -p /opt/ibm/wlp/usr/shared/resources/lib.index.cache     && mkdir -p /home/default     && mkdir /output     && chmod -t /output     && rm -rf /output     && ln -s $WLP_OUTPUT_DIR/defaultServer /output     && ln -s /opt/ibm/wlp/usr/servers/defaultServer /config     && ln -s /opt/ibm/wlp /liberty     && ln -s /opt/ibm/fixes /fixes     && ln -s /opt/ibm/wlp/usr/shared/resources/lib.index.cache /lib.index.cache     && mkdir -p /config/configDropins/defaults     && mkdir -p /config/configDropins/overrides     && chown -R 1001:0 /config     && chmod -R g+rw /config     && chown -R 1001:0 /opt/ibm/helpers     && chmod -R ug+rwx /opt/ibm/helpers     && chown -R 1001:0 /opt/ibm/fixes     && chmod -R g+rwx /opt/ibm/fixes     && chown -R 1001:0 /opt/ibm/wlp/usr     && chmod -R g+rw /opt/ibm/wlp/usr     && chown -R 1001:0 /opt/ibm/wlp/output     && chmod -R g+rw /opt/ibm/wlp/output     && chown -R 1001:0 /etc/wlp     && chmod -R g+rw /etc/wlp     && chown -R 1001:0 /home/default     && chmod -R g+rw /home/default     && ln -s /logs /liberty/logs     && mkdir /serviceability     && chown -R 1001:0 /serviceability     && chmod -R g+rw /serviceability # buildkit
# Wed, 16 Dec 2026 04:08:51 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN if [ "$OPENJ9_SCC" = "true" ]; then populate_scc.sh; fi     && rm -rf /output/messaging /output/resources/security /logs/* $WLP_OUTPUT_DIR/.classCache     && chown -R 1001:0 /opt/ibm/wlp/output     && chmod -R g+rwx /opt/ibm/wlp/output # buildkit
# Wed, 16 Dec 2026 04:08:51 GMT
ENV RANDFILE=/tmp/.rnd IBM_JAVA_OPTIONS=-Xshareclasses:name=liberty,readonly,nonfatal,cacheDir=/output/.classCache/ -Dosgi.checkConfiguration=false -XX:+UseContainerSupport
# Wed, 16 Dec 2026 04:08:51 GMT
USER 1001
# Wed, 16 Dec 2026 04:08:51 GMT
EXPOSE map[9080/tcp:{} 9443/tcp:{}]
# Wed, 16 Dec 2026 04:08:51 GMT
ENTRYPOINT ["/opt/ibm/helpers/runtime/docker-server.sh"]
# Wed, 16 Dec 2026 04:08:51 GMT
CMD ["/opt/ibm/wlp/bin/server" "run" "defaultServer"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff0c4d79e6ddd3b71237c926c385658eb16ba898ff6e1974f81a9dee79434e91`  
		Last Modified: Wed, 16 Dec 2026 02:43:45 GMT  
		Size: 1.4 MB (1388756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85944df32ffe328887db94bb9441e884de8aa7646c2ede9527300168a21ddd5e`  
		Last Modified: Wed, 16 Dec 2026 02:43:48 GMT  
		Size: 136.9 MB (136944190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d9da99c4e4832991f158673bb6ef2bd0e380d4fa5104fc07803d25ddb309bdb`  
		Last Modified: Wed, 16 Dec 2026 04:09:29 GMT  
		Size: 114.5 KB (114462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe8ee5f69101b2271c45a763e396d47f629ddd69b5085861bbbd5f6a6e34bed3`  
		Last Modified: Wed, 16 Dec 2026 04:09:30 GMT  
		Size: 18.1 MB (18120611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90d5b9165120aaa82b1627857470457e5918ce444fbfa0602ee12e80839f421e`  
		Last Modified: Wed, 16 Dec 2026 04:09:29 GMT  
		Size: 581.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7ca6e0fe7a65a07cbe36fca4dfd78eafda2396c989b23b33fe58e17d6f04781`  
		Last Modified: Wed, 16 Dec 2026 04:09:29 GMT  
		Size: 1.5 KB (1522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72956e4b9e1a82a903b13bcfc27d47218aa7af65f0055bbfd4829f1156e9775e`  
		Last Modified: Wed, 16 Dec 2026 04:09:30 GMT  
		Size: 14.8 KB (14787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d93d792e1b145bef65f1f028fd980a56b14a8130e7307e550f33540ec022fc8b`  
		Last Modified: Wed, 16 Dec 2026 04:09:30 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a67a884f2078975ca2be1505be1966ac614265cbf6ebc67596227014666f7267`  
		Last Modified: Wed, 16 Dec 2026 04:09:30 GMT  
		Size: 15.7 KB (15659 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96da8ee5105a46eb823f45208ee11fa8848cb845088d56576be6933781b81288`  
		Last Modified: Wed, 16 Dec 2026 04:09:31 GMT  
		Size: 5.8 MB (5813109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `websphere-liberty:kernel-java8-ibmjava` - unknown; unknown

```console
$ docker pull websphere-liberty@sha256:300539b2737e60212c7e401a791ba4fa4f78ed11127e34d488666218f0b3cf66
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2406958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71101d47c6d4181c8c37ae4c21cfc98f95bb39f7a1ce41bb1db7e288298850d1`

```dockerfile
```

-	Layers:
	-	`sha256:3f891bda70ce90f17ed32d8d01bd0d8fd946cb71d349053245d30ac464605186`  
		Last Modified: Wed, 16 Dec 2026 04:09:29 GMT  
		Size: 2.4 MB (2367836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0292161540a3c4b7f91f73ec1ebb6827979e133338e11a98bc1571eba2595227`  
		Last Modified: Wed, 16 Dec 2026 04:09:29 GMT  
		Size: 39.1 KB (39122 bytes)  
		MIME: application/vnd.in-toto+json

### `websphere-liberty:kernel-java8-ibmjava` - linux; ppc64le

```console
$ docker pull websphere-liberty@sha256:2a6c7059670b2858acdfad598da78bc41de2d95e820de504ee001cfa30ff3d9b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.7 MB (197677262 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a74572db81d7253e111edc6e0dded07de395114db2e7fb8fd341fbaf0c296adf`
-	Entrypoint: `["\/opt\/ibm\/helpers\/runtime\/docker-server.sh"]`
-	Default Command: `["\/opt\/ibm\/wlp\/bin\/server","run","defaultServer"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:46:40 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Wed, 16 Dec 2026 04:46:40 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:46:40 GMT
ENV JAVA_VERSION=8.0.8.76
# Wed, 16 Dec 2026 04:47:21 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='56d2942dc8d525ffb5ecf41a2e0994ea025b8b1c9ca200f636e19821b4d80368';          YML_FILE='8.0/jre/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='b3cbd250bbd5c5224bec54cf1e2d7b480456039a434b17aa1ba057a21802f9d6';          YML_FILE='8.0/jre/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='bc7441950030c7d4fc1045a6cc464a179e365990f8b8b293b7a0b936497563bc';          YML_FILE='8.0/jre/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Wed, 16 Dec 2026 04:47:21 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
# Wed, 16 Dec 2026 10:27:40 GMT
USER root
# Wed, 16 Dec 2026 10:27:40 GMT
ARG VERBOSE=false
# Wed, 16 Dec 2026 10:27:40 GMT
ARG OPENJ9_SCC=true
# Wed, 16 Dec 2026 10:27:40 GMT
ARG LIBERTY_VERSION=26.0.0.11
# Wed, 16 Dec 2026 10:27:40 GMT
ARG LIBERTY_BUILD_LABEL=cl261120261020-2242
# Wed, 16 Dec 2026 10:27:40 GMT
ARG LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2
# Wed, 16 Dec 2026 10:27:40 GMT
LABEL org.opencontainers.image.authors=Leo Christy Jesuraj, Thomas Watson, Wendy Raschke, Michal Broz org.opencontainers.image.vendor=IBM org.opencontainers.image.url=https://github.com/WASdev/ci.docker org.opencontainers.image.documentation=https://www.ibm.com/support/knowledgecenter/SSAW57_liberty/com.ibm.websphere.wlp.nd.multiplatform.doc/ae/cwlp_about.html org.opencontainers.image.version=26.0.0.11 org.opencontainers.image.revision=cl261120261020-2242 org.opencontainers.image.description=This image contains the WebSphere Liberty runtime with IBM Semeru Runtime Open Edition OpenJDK with OpenJ9 and Ubuntu as the base OS.  For more information on this image please see https://ibm.biz/wl-app-image-template org.opencontainers.image.title=IBM WebSphere Liberty liberty.version=26.0.0.11 com.ibm.websphere.liberty.version=26.0.0.11
# Wed, 16 Dec 2026 10:27:40 GMT
ENV PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/ibm/wlp/bin:/opt/ibm/helpers/build:/opt/ibm/helpers/runtime
# Wed, 16 Dec 2026 10:27:40 GMT
LABEL ProductID=fbf6a96d49214c0abc6a3bc5da6e48cd ProductName=WebSphere Application Server Liberty ProductVersion=26.0.0.11 BuildLabel=cl261120261020-2242
# Wed, 16 Dec 2026 10:27:40 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2
RUN set -eux;     apt-get update;     apt-get install -y curl;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_aarch64';          DUMB_INIT_SHA256=b7d648f97154a99c539b63c55979cd29f005f88430fb383007fe3458340b795e;          ;;        amd64|x86_64)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_x86_64';          DUMB_INIT_SHA256=e874b55f3279ca41415d290c512a7ba9d08f98041b28ae7c2acb19a545f1c4df;          ;;        ppc64el|ppc64le)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_ppc64le';          DUMB_INIT_SHA256=3d15e80e29f0f4fa1fc686b00613a2220bc37e83a35283d4b4cca1fbd0a5609f;          ;;        s390x)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_s390x';          DUMB_INIT_SHA256=47e4601b152fc6dcb1891e66c30ecc62a2939fd7ffd1515a7c30f281cfec53b7;          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /usr/bin/dumb-init ${DUMB_INIT_URL};     echo "${DUMB_INIT_SHA256} */usr/bin/dumb-init" | sha256sum -c -;     chmod +x /usr/bin/dumb-init;     apt-get purge --auto-remove -y curl;     rm -rf /var/lib/apt/lists/*; # buildkit
# Wed, 16 Dec 2026 10:27:40 GMT
ARG LIBERTY_URL
# Wed, 16 Dec 2026 10:27:40 GMT
ARG DOWNLOAD_OPTIONS=
# Wed, 16 Dec 2026 10:27:58 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN apt-get update     && apt-get install -y --no-install-recommends unzip wget openssl     && rm -rf /var/lib/apt/lists/*     && mkdir -p /licenses/     && useradd -u 1001 -r -g 0 -s /usr/sbin/nologin default     && LIBERTY_URL=${LIBERTY_URL:-$(wget -q -O - https://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/wasdev/downloads/wlp/index.yml | grep -E "^\s*kernel:.*${LIBERTY_VERSION}\.zip" | sed -n 's/\s*kernel:\s//p' | tr -d '\r' )}      && wget $DOWNLOAD_OPTIONS $LIBERTY_URL -U UA-IBM-WebSphere-Liberty-Docker -O /tmp/wlp.zip     && echo "$LIBERTY_SHA  /tmp/wlp.zip" > /tmp/wlp.zip.sha1     && sha1sum -c /tmp/wlp.zip.sha1     && unzip -q /tmp/wlp.zip -d /opt/ibm     && rm /tmp/wlp.zip     && chown -R 1001:0 /opt/ibm/wlp     && chmod -R g+rw /opt/ibm/wlp     && cp -a /opt/ibm/wlp/lafiles/. /licenses/     && apt-get purge --auto-remove -y unzip     && apt-get purge --auto-remove -y wget     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 10:27:58 GMT
ENV LOG_DIR=/liberty/logs WLP_OUTPUT_DIR=/opt/ibm/wlp/output OPENJ9_SCC=true ENABLE_HTTP_PORT=true
# Wed, 16 Dec 2026 10:28:00 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN /opt/ibm/wlp/bin/server create     && rm -rf $WLP_OUTPUT_DIR/.classCache /output/workarea     && rm -rf /opt/ibm/wlp/usr/servers/defaultServer/server.env # buildkit
# Wed, 16 Dec 2026 10:28:01 GMT
COPY NOTICES /opt/ibm/NOTICES # buildkit
# Wed, 16 Dec 2026 10:28:01 GMT
COPY helpers-common/ /opt/ibm/helpers/ # buildkit
# Wed, 16 Dec 2026 10:28:01 GMT
COPY fixes/ /opt/ibm/fixes/ # buildkit
# Wed, 16 Dec 2026 10:28:02 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN mkdir /logs     && chown -R 1001:0 /logs     && chmod -R g+rw /logs     && mkdir /etc/wlp     && mkdir -p /opt/ibm/wlp/usr/shared/resources/lib.index.cache     && mkdir -p /home/default     && mkdir /output     && chmod -t /output     && rm -rf /output     && ln -s $WLP_OUTPUT_DIR/defaultServer /output     && ln -s /opt/ibm/wlp/usr/servers/defaultServer /config     && ln -s /opt/ibm/wlp /liberty     && ln -s /opt/ibm/fixes /fixes     && ln -s /opt/ibm/wlp/usr/shared/resources/lib.index.cache /lib.index.cache     && mkdir -p /config/configDropins/defaults     && mkdir -p /config/configDropins/overrides     && chown -R 1001:0 /config     && chmod -R g+rw /config     && chown -R 1001:0 /opt/ibm/helpers     && chmod -R ug+rwx /opt/ibm/helpers     && chown -R 1001:0 /opt/ibm/fixes     && chmod -R g+rwx /opt/ibm/fixes     && chown -R 1001:0 /opt/ibm/wlp/usr     && chmod -R g+rw /opt/ibm/wlp/usr     && chown -R 1001:0 /opt/ibm/wlp/output     && chmod -R g+rw /opt/ibm/wlp/output     && chown -R 1001:0 /etc/wlp     && chmod -R g+rw /etc/wlp     && chown -R 1001:0 /home/default     && chmod -R g+rw /home/default     && ln -s /logs /liberty/logs     && mkdir /serviceability     && chown -R 1001:0 /serviceability     && chmod -R g+rw /serviceability # buildkit
# Wed, 16 Dec 2026 10:28:19 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN if [ "$OPENJ9_SCC" = "true" ]; then populate_scc.sh; fi     && rm -rf /output/messaging /output/resources/security /logs/* $WLP_OUTPUT_DIR/.classCache     && chown -R 1001:0 /opt/ibm/wlp/output     && chmod -R g+rwx /opt/ibm/wlp/output # buildkit
# Wed, 16 Dec 2026 10:28:19 GMT
ENV RANDFILE=/tmp/.rnd IBM_JAVA_OPTIONS=-Xshareclasses:name=liberty,readonly,nonfatal,cacheDir=/output/.classCache/ -Dosgi.checkConfiguration=false -XX:+UseContainerSupport
# Wed, 16 Dec 2026 10:28:19 GMT
USER 1001
# Wed, 16 Dec 2026 10:28:19 GMT
EXPOSE map[9080/tcp:{} 9443/tcp:{}]
# Wed, 16 Dec 2026 10:28:19 GMT
ENTRYPOINT ["/opt/ibm/helpers/runtime/docker-server.sh"]
# Wed, 16 Dec 2026 10:28:19 GMT
CMD ["/opt/ibm/wlp/bin/server" "run" "defaultServer"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7adfa540a12d100e109ce0db8afd484f0d9aa651308e34ba5755d8b73648a1e6`  
		Last Modified: Wed, 16 Dec 2026 04:48:23 GMT  
		Size: 1.5 MB (1475861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26f36b081930b3da348c60c423630601f56f042e7311ab789b0ffbf5348e28e9`  
		Last Modified: Wed, 16 Dec 2026 04:48:26 GMT  
		Size: 137.5 MB (137529712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a8714a268beffd746f371b3300f042cd3b455a8b47d6c9801955d943c9405e`  
		Last Modified: Wed, 16 Dec 2026 10:29:22 GMT  
		Size: 118.6 KB (118637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb643f328b23f6fdb172bedd2192a554945605f433a4df269c1e4fe6f33ef448`  
		Last Modified: Wed, 16 Dec 2026 10:29:22 GMT  
		Size: 18.1 MB (18120587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30d08faab0b5be9fd13ec790e19d4116c5f99973f45702525ef592037f7e44f7`  
		Last Modified: Wed, 16 Dec 2026 10:29:22 GMT  
		Size: 589.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a860d885f5d2c9e4e1144c77795d723992cef863d870b776055cc89abd8f9ad`  
		Last Modified: Wed, 16 Dec 2026 10:29:22 GMT  
		Size: 1.5 KB (1524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5d11ab66fb85f728bc787810b2669ae4420c7a2ac791d129a1ce94f5ddb4b6d`  
		Last Modified: Wed, 16 Dec 2026 10:29:23 GMT  
		Size: 14.8 KB (14788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400c7c266d31cadda5043d8f6a0860796f26fef4ca73c478cc125bf09c074302`  
		Last Modified: Wed, 16 Dec 2026 10:29:23 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddf1a4cfb5b38eeab1dc7f51a0c6032db4cd6ca416e288a670cdbe9c93ccd9aa`  
		Last Modified: Wed, 16 Dec 2026 10:29:23 GMT  
		Size: 15.7 KB (15669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4433e860b5eb65fc8f55341c33625d024c1e32ec2d46cb70980c53f3d923e2cc`  
		Last Modified: Wed, 16 Dec 2026 10:29:24 GMT  
		Size: 5.6 MB (5568655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `websphere-liberty:kernel-java8-ibmjava` - unknown; unknown

```console
$ docker pull websphere-liberty@sha256:54ff42946c2a26cc2bf146a010cc4a167f46991b545225874fd43eb7b91367b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2410252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:564586d7f1ca39e3866870706230b3bdd02b25390bc93802853bcbe15f5e2c01`

```dockerfile
```

-	Layers:
	-	`sha256:8ad143ae8623cb71755e9ca0baba1609ad202187779dd7d71ce4079f5ff59a00`  
		Last Modified: Wed, 16 Dec 2026 10:29:22 GMT  
		Size: 2.4 MB (2371084 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06c8478c8ea7650835900bc364a9a9427c584a8df69448374ec61d9b7f077714`  
		Last Modified: Wed, 16 Dec 2026 10:29:22 GMT  
		Size: 39.2 KB (39168 bytes)  
		MIME: application/vnd.in-toto+json

### `websphere-liberty:kernel-java8-ibmjava` - linux; s390x

```console
$ docker pull websphere-liberty@sha256:2c7f23a9681ee76317beaa3db3bc8b32959342ee6e0e697be62f4ed6560da6dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.3 MB (192327602 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f06300f1be7fc6ca1bbfcc3338d2717a4d765289369d581e688298ff0e2acfd0`
-	Entrypoint: `["\/opt\/ibm\/helpers\/runtime\/docker-server.sh"]`
-	Default Command: `["\/opt\/ibm\/wlp\/bin\/server","run","defaultServer"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:48 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:48 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:48 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:49 GMT
ADD file:30824c4c48e357fcf148e8ee0fe3cf5cf087fee59fee3fc774223970266785b5 in / 
# Mon, 14 Dec 2026 20:14:49 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:16:25 GMT
MAINTAINER Jayashree Gopi <jayasg12@in.ibm.com> (@jayasg12)
# Wed, 16 Dec 2026 04:16:25 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends wget ca-certificates     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:16:25 GMT
ENV JAVA_VERSION=8.0.8.76
# Wed, 16 Dec 2026 04:17:11 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64|x86_64)          ESUM='56d2942dc8d525ffb5ecf41a2e0994ea025b8b1c9ca200f636e19821b4d80368';          YML_FILE='8.0/jre/linux/x86_64/index.yml';          ;;        ppc64el|ppc64le)          ESUM='b3cbd250bbd5c5224bec54cf1e2d7b480456039a434b17aa1ba057a21802f9d6';          YML_FILE='8.0/jre/linux/ppc64le/index.yml';          ;;        s390x)          ESUM='bc7441950030c7d4fc1045a6cc464a179e365990f8b8b293b7a0b936497563bc';          YML_FILE='8.0/jre/linux/s390x/index.yml';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     BASE_URL="https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/meta/";     wget -q -U UA_IBM_JAVA_Docker -O /tmp/index.yml ${BASE_URL}/${YML_FILE};     JAVA_URL=$(sed -n '/^'${JAVA_VERSION}:'/{n;s/\s*uri:\s//p}'< /tmp/index.yml);     wget -q -U UA_IBM_JAVA_Docker -O /tmp/ibm-java.tgz ${JAVA_URL};     echo "${ESUM}  /tmp/ibm-java.tgz" | sha256sum -c -;     mkdir -p /opt/ibm/java;     tar -xf /tmp/ibm-java.tgz -C /opt/ibm/java --strip-components=1;     rm -f /tmp/index.yml;     rm -f /tmp/ibm-java.tgz; # buildkit
# Wed, 16 Dec 2026 04:17:11 GMT
ENV JAVA_HOME=/opt/ibm/java/jre PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin IBM_JAVA_OPTIONS=-XX:+UseContainerSupport
# Wed, 16 Dec 2026 06:05:46 GMT
USER root
# Wed, 16 Dec 2026 06:05:46 GMT
ARG VERBOSE=false
# Wed, 16 Dec 2026 06:05:46 GMT
ARG OPENJ9_SCC=true
# Wed, 16 Dec 2026 06:05:46 GMT
ARG LIBERTY_VERSION=26.0.0.11
# Wed, 16 Dec 2026 06:05:46 GMT
ARG LIBERTY_BUILD_LABEL=cl261120261020-2242
# Wed, 16 Dec 2026 06:05:46 GMT
ARG LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2
# Wed, 16 Dec 2026 06:05:46 GMT
LABEL org.opencontainers.image.authors=Leo Christy Jesuraj, Thomas Watson, Wendy Raschke, Michal Broz org.opencontainers.image.vendor=IBM org.opencontainers.image.url=https://github.com/WASdev/ci.docker org.opencontainers.image.documentation=https://www.ibm.com/support/knowledgecenter/SSAW57_liberty/com.ibm.websphere.wlp.nd.multiplatform.doc/ae/cwlp_about.html org.opencontainers.image.version=26.0.0.11 org.opencontainers.image.revision=cl261120261020-2242 org.opencontainers.image.description=This image contains the WebSphere Liberty runtime with IBM Semeru Runtime Open Edition OpenJDK with OpenJ9 and Ubuntu as the base OS.  For more information on this image please see https://ibm.biz/wl-app-image-template org.opencontainers.image.title=IBM WebSphere Liberty liberty.version=26.0.0.11 com.ibm.websphere.liberty.version=26.0.0.11
# Wed, 16 Dec 2026 06:05:46 GMT
ENV PATH=/opt/ibm/java/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/ibm/wlp/bin:/opt/ibm/helpers/build:/opt/ibm/helpers/runtime
# Wed, 16 Dec 2026 06:05:46 GMT
LABEL ProductID=fbf6a96d49214c0abc6a3bc5da6e48cd ProductName=WebSphere Application Server Liberty ProductVersion=26.0.0.11 BuildLabel=cl261120261020-2242
# Wed, 16 Dec 2026 06:05:46 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2
RUN set -eux;     apt-get update;     apt-get install -y curl;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        aarch64|arm64)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_aarch64';          DUMB_INIT_SHA256=b7d648f97154a99c539b63c55979cd29f005f88430fb383007fe3458340b795e;          ;;        amd64|x86_64)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_x86_64';          DUMB_INIT_SHA256=e874b55f3279ca41415d290c512a7ba9d08f98041b28ae7c2acb19a545f1c4df;          ;;        ppc64el|ppc64le)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_ppc64le';          DUMB_INIT_SHA256=3d15e80e29f0f4fa1fc686b00613a2220bc37e83a35283d4b4cca1fbd0a5609f;          ;;        s390x)          DUMB_INIT_URL='https://github.com/Yelp/dumb-init/releases/download/v1.2.5/dumb-init_1.2.5_s390x';          DUMB_INIT_SHA256=47e4601b152fc6dcb1891e66c30ecc62a2939fd7ffd1515a7c30f281cfec53b7;          ;;       *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     curl -LfsSo /usr/bin/dumb-init ${DUMB_INIT_URL};     echo "${DUMB_INIT_SHA256} */usr/bin/dumb-init" | sha256sum -c -;     chmod +x /usr/bin/dumb-init;     apt-get purge --auto-remove -y curl;     rm -rf /var/lib/apt/lists/*; # buildkit
# Wed, 16 Dec 2026 06:05:46 GMT
ARG LIBERTY_URL
# Wed, 16 Dec 2026 06:05:46 GMT
ARG DOWNLOAD_OPTIONS=
# Wed, 16 Dec 2026 06:05:59 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN apt-get update     && apt-get install -y --no-install-recommends unzip wget openssl     && rm -rf /var/lib/apt/lists/*     && mkdir -p /licenses/     && useradd -u 1001 -r -g 0 -s /usr/sbin/nologin default     && LIBERTY_URL=${LIBERTY_URL:-$(wget -q -O - https://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/wasdev/downloads/wlp/index.yml | grep -E "^\s*kernel:.*${LIBERTY_VERSION}\.zip" | sed -n 's/\s*kernel:\s//p' | tr -d '\r' )}      && wget $DOWNLOAD_OPTIONS $LIBERTY_URL -U UA-IBM-WebSphere-Liberty-Docker -O /tmp/wlp.zip     && echo "$LIBERTY_SHA  /tmp/wlp.zip" > /tmp/wlp.zip.sha1     && sha1sum -c /tmp/wlp.zip.sha1     && unzip -q /tmp/wlp.zip -d /opt/ibm     && rm /tmp/wlp.zip     && chown -R 1001:0 /opt/ibm/wlp     && chmod -R g+rw /opt/ibm/wlp     && cp -a /opt/ibm/wlp/lafiles/. /licenses/     && apt-get purge --auto-remove -y unzip     && apt-get purge --auto-remove -y wget     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:05:59 GMT
ENV LOG_DIR=/liberty/logs WLP_OUTPUT_DIR=/opt/ibm/wlp/output OPENJ9_SCC=true ENABLE_HTTP_PORT=true
# Wed, 16 Dec 2026 06:06:00 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN /opt/ibm/wlp/bin/server create     && rm -rf $WLP_OUTPUT_DIR/.classCache /output/workarea     && rm -rf /opt/ibm/wlp/usr/servers/defaultServer/server.env # buildkit
# Wed, 16 Dec 2026 06:06:00 GMT
COPY NOTICES /opt/ibm/NOTICES # buildkit
# Wed, 16 Dec 2026 06:06:00 GMT
COPY helpers-common/ /opt/ibm/helpers/ # buildkit
# Wed, 16 Dec 2026 06:06:00 GMT
COPY fixes/ /opt/ibm/fixes/ # buildkit
# Wed, 16 Dec 2026 06:06:00 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN mkdir /logs     && chown -R 1001:0 /logs     && chmod -R g+rw /logs     && mkdir /etc/wlp     && mkdir -p /opt/ibm/wlp/usr/shared/resources/lib.index.cache     && mkdir -p /home/default     && mkdir /output     && chmod -t /output     && rm -rf /output     && ln -s $WLP_OUTPUT_DIR/defaultServer /output     && ln -s /opt/ibm/wlp/usr/servers/defaultServer /config     && ln -s /opt/ibm/wlp /liberty     && ln -s /opt/ibm/fixes /fixes     && ln -s /opt/ibm/wlp/usr/shared/resources/lib.index.cache /lib.index.cache     && mkdir -p /config/configDropins/defaults     && mkdir -p /config/configDropins/overrides     && chown -R 1001:0 /config     && chmod -R g+rw /config     && chown -R 1001:0 /opt/ibm/helpers     && chmod -R ug+rwx /opt/ibm/helpers     && chown -R 1001:0 /opt/ibm/fixes     && chmod -R g+rwx /opt/ibm/fixes     && chown -R 1001:0 /opt/ibm/wlp/usr     && chmod -R g+rw /opt/ibm/wlp/usr     && chown -R 1001:0 /opt/ibm/wlp/output     && chmod -R g+rw /opt/ibm/wlp/output     && chown -R 1001:0 /etc/wlp     && chmod -R g+rw /etc/wlp     && chown -R 1001:0 /home/default     && chmod -R g+rw /home/default     && ln -s /logs /liberty/logs     && mkdir /serviceability     && chown -R 1001:0 /serviceability     && chmod -R g+rw /serviceability # buildkit
# Wed, 16 Dec 2026 06:06:06 GMT
# ARGS: VERBOSE=false OPENJ9_SCC=true LIBERTY_VERSION=26.0.0.11 LIBERTY_BUILD_LABEL=cl261120261020-2242 LIBERTY_SHA=1ed87cab36ef85ecba1b342ffb44c0b277562ae2 LIBERTY_URL= DOWNLOAD_OPTIONS=
RUN if [ "$OPENJ9_SCC" = "true" ]; then populate_scc.sh; fi     && rm -rf /output/messaging /output/resources/security /logs/* $WLP_OUTPUT_DIR/.classCache     && chown -R 1001:0 /opt/ibm/wlp/output     && chmod -R g+rwx /opt/ibm/wlp/output # buildkit
# Wed, 16 Dec 2026 06:06:06 GMT
ENV RANDFILE=/tmp/.rnd IBM_JAVA_OPTIONS=-Xshareclasses:name=liberty,readonly,nonfatal,cacheDir=/output/.classCache/ -Dosgi.checkConfiguration=false -XX:+UseContainerSupport
# Wed, 16 Dec 2026 06:06:06 GMT
USER 1001
# Wed, 16 Dec 2026 06:06:06 GMT
EXPOSE map[9080/tcp:{} 9443/tcp:{}]
# Wed, 16 Dec 2026 06:06:06 GMT
ENTRYPOINT ["/opt/ibm/helpers/runtime/docker-server.sh"]
# Wed, 16 Dec 2026 06:06:06 GMT
CMD ["/opt/ibm/wlp/bin/server" "run" "defaultServer"]
```

-	Layers:
	-	`sha256:baf3956426b583406249fa33cb11a6b6f45d2739c7afe9bd83a5e028ed571c81`  
		Last Modified: Mon, 14 Dec 2026 21:36:04 GMT  
		Size: 28.3 MB (28347483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc9ffb11627e20174ff2dec982c254e6a14397fe68871712c3ade3cf70265396`  
		Last Modified: Wed, 16 Dec 2026 04:17:54 GMT  
		Size: 1.4 MB (1395045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd1bbb7648c9e1c0d18fd62b28c3ad6b6b8413cd911800a41a16f2b0816afa48`  
		Last Modified: Wed, 16 Dec 2026 04:17:56 GMT  
		Size: 138.3 MB (138252765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:492df9008e12d6b411dcb274220ae30ef4b9f6504da97586fb0380bcc8f13f21`  
		Last Modified: Wed, 16 Dec 2026 06:06:53 GMT  
		Size: 115.3 KB (115280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bd8a3ae1af6aaaa947977084da04196c2e480e43c0262490d43b6b0c33ce3a0`  
		Last Modified: Wed, 16 Dec 2026 06:06:53 GMT  
		Size: 18.1 MB (18120123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54fb3acbf28d467acefb47f39611033dbb41c9b30e8691e64599c4bc33d031c4`  
		Last Modified: Wed, 16 Dec 2026 06:06:53 GMT  
		Size: 581.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ed134b682d4a0132661e3aa3a76b154d3ced0301b4984671f8f1781cc9cfc11`  
		Last Modified: Wed, 16 Dec 2026 06:06:53 GMT  
		Size: 1.5 KB (1522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:236b5b9c153bd5edbcef29dee1369e50ca9738fd5e273341dfb6fb09671613d3`  
		Last Modified: Wed, 16 Dec 2026 06:06:54 GMT  
		Size: 14.8 KB (14788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c12daa6307cbe5d03bfbef3a69bdbc2e454e88da3f71ef3148190b353978fbc2`  
		Last Modified: Wed, 16 Dec 2026 06:06:54 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cec21390fbb6740edc1875e6cb05bf1951bfee43fd23b1920a13bdc18e86d2f8`  
		Last Modified: Wed, 16 Dec 2026 06:06:54 GMT  
		Size: 15.7 KB (15652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8b1aea61ca429971c0e50fc8de0b845db3ad97c376f70eff53adbfe15ae103f`  
		Last Modified: Wed, 16 Dec 2026 06:06:55 GMT  
		Size: 6.1 MB (6064117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `websphere-liberty:kernel-java8-ibmjava` - unknown; unknown

```console
$ docker pull websphere-liberty@sha256:eb16ada89bd43cb450388642b86638bd199187c3f568fffd336e96095cc871ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2405611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6559b05c1ea1094f1b0b8acf6afc8ac8d5c6ec8bec7c8d99f84b02a8679a94f4`

```dockerfile
```

-	Layers:
	-	`sha256:582caf506183bd07d9f322b1fdbcdd584c7074193d886f58a03823512cd9258e`  
		Last Modified: Wed, 16 Dec 2026 06:06:53 GMT  
		Size: 2.4 MB (2366490 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:665367cb1a5cc5928a8be67edc60d23f3663bb43db59ac0729df9339d50c33c6`  
		Last Modified: Wed, 16 Dec 2026 06:06:53 GMT  
		Size: 39.1 KB (39121 bytes)  
		MIME: application/vnd.in-toto+json
