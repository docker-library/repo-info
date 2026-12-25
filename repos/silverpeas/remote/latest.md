## `silverpeas:latest`

```console
$ docker pull silverpeas@sha256:02634dbf397b4480ef3283f3da390fc00ff59586cd5b5f978be8c2114d4f14ce
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `silverpeas:latest` - linux; amd64

```console
$ docker pull silverpeas@sha256:43cb5ea333464425c803dd454f85eb8dc248608b0b28d41608288cd0361f90c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.8 GB (1819143483 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc3a6c80c80f8b9cb5d8dfd27b9ec4d57b404a85a31dbfa1cddc4c13ad14efa0`
-	Default Command: `["\/opt\/run.sh"]`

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
# Thu, 24 Dec 2026 22:31:27 GMT
MAINTAINER Miguel Moquillon "miguel.moquillon@silverpeas.org"
# Thu, 24 Dec 2026 22:31:27 GMT
ENV TERM=xterm
# Thu, 24 Dec 2026 22:31:27 GMT
RUN apt-get update   && apt-get install -y --no-install-recommends tzdata   && apt-get install -y --no-install-recommends     apt-utils     iputils-ping     curl     wget     vim     locales     language-pack-en     language-pack-fr     procps     net-tools     zip     unzip     openjdk-11-jdk     ffmpeg     imagemagick     ghostscript     libreoffice     ure     gpgv   && rm -rf /var/lib/apt/lists/*   && update-ca-certificates -f # buildkit
# Thu, 24 Dec 2026 22:31:29 GMT
RUN wget -nc https://www.silverpeas.org/files/swftools-bin-0.9.2.zip   && echo 'd40bd091c84bde2872f2733a3c767b3a686c8e8477a3af3a96ef347cf05c5e43 swftools-bin-0.9.2.zip' | sha256sum -c --status -   && unzip swftools-bin-0.9.2.zip -d /   && rm swftools-bin-0.9.2.zip # buildkit
# Thu, 24 Dec 2026 22:31:32 GMT
RUN wget -nc https://www.silverpeas.org/files/pdf2json-bin-0.68.zip   && echo 'eec849cdd75224f9d44c0999ed1fbe8764a773d8ab0cf7fff4bf922ab81c9f84 pdf2json-bin-0.68.zip' | sha256sum -c --status -   && unzip pdf2json-bin-0.68.zip -d /   && rm pdf2json-bin-0.68.zip # buildkit
# Thu, 24 Dec 2026 22:31:32 GMT
ARG DEFAULT_LOCALE=en_US.UTF-8
# Thu, 24 Dec 2026 22:31:56 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen   && echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen   && echo "de_DE.UTF-8 UTF-8" >> /etc/locale.gen   && locale-gen   && update-locale LANG=${DEFAULT_LOCALE} LANGUAGE=${DEFAULT_LOCALE} LC_ALL=${DEFAULT_LOCALE} # buildkit
# Thu, 24 Dec 2026 22:31:56 GMT
ENV LANG=en_US.UTF-8
# Thu, 24 Dec 2026 22:31:56 GMT
ENV LANGUAGE=en_US.UTF-8
# Thu, 24 Dec 2026 22:31:56 GMT
ENV LC_ALL=en_US.UTF-8
# Thu, 24 Dec 2026 22:31:56 GMT
ENV PING_ON=1
# Thu, 24 Dec 2026 22:31:56 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN { 		echo '#!/bin/sh'; 		echo 'set -e'; 		echo; 		echo 'dirname "$(dirname "$(readlink -f "$(which javac || which java)")")"'; 	} > /usr/local/bin/docker-java-home 	&& chmod +x /usr/local/bin/docker-java-home # buildkit
# Thu, 24 Dec 2026 22:31:56 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN ln -svT "/usr/lib/jvm/java-11-openjdk-$(dpkg --print-architecture)" /docker-java-home # buildkit
# Thu, 24 Dec 2026 22:31:56 GMT
ENV JAVA_HOME=/docker-java-home
# Thu, 24 Dec 2026 22:31:56 GMT
ENV SILVERPEAS_HOME=/opt/silverpeas
# Thu, 24 Dec 2026 22:31:56 GMT
ENV JBOSS_HOME=/opt/wildfly
# Thu, 24 Dec 2026 22:31:56 GMT
ENV SILVERPEAS_VERSION=6.4.10
# Thu, 24 Dec 2026 22:31:56 GMT
ENV WILDFLY_VERSION=26.1.3
# Thu, 24 Dec 2026 22:31:56 GMT
LABEL name=Silverpeas 6.4.10 description=Image to install and to run Silverpeas 6.4.10 vendor=Silverpeas version=6.4.10 build=1
# Thu, 24 Dec 2026 22:32:20 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc   && gpg --keyserver keys.openpgp.org --recv-keys 3F4657EF9C591F2FEA458FEBC19391EB3DF442B6   && gpg --batch --verify silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/wildfly-${WILDFLY_VERSION}.Final.zip   && unzip silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip -d /opt   && unzip wildfly-${WILDFLY_VERSION}.Final.zip -d /opt   && mv /opt/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?} /opt/silverpeas   && mv /opt/wildfly-${WILDFLY_VERSION}.Final /opt/wildfly   && wget -nc https://www.silverpeas.org/files/oak-migrate.zip   && echo '87009e55520e74b5d2a386f4ebc843ee43cd1f25ca5138f342a94a31add3cfbd oak-migrate.zip' | sha256sum -c --status -   && mkdir -p /opt/oak-migration   && unzip oak-migrate.zip -d /opt/oak-migration/   && chmod +x /opt/oak-migration/oak-migrate.sh   && rm *.zip   && mkdir -p /root/.m2 # buildkit
# Thu, 24 Dec 2026 22:32:20 GMT
COPY src/settings.xml /root/.m2/ # buildkit
# Thu, 24 Dec 2026 22:32:20 GMT
COPY src/silverpeas.gradle /opt/silverpeas/bin/ # buildkit
# Thu, 24 Dec 2026 22:32:20 GMT
WORKDIR /opt/silverpeas/bin
# Thu, 24 Dec 2026 22:32:20 GMT
COPY src/run.sh /opt/ # buildkit
# Thu, 24 Dec 2026 22:32:20 GMT
COPY src/converter.groovy /opt/silverpeas/configuration/silverpeas/ # buildkit
# Thu, 24 Dec 2026 22:33:41 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN set -eux;   sed -i -e "s/SILVERPEAS_VERSION/${SILVERPEAS_VERSION}/g" ${SILVERPEAS_HOME}/bin/silverpeas.gradle;   echo "Construct Silverpeas ${SILVERPEAS_VERSION}";   ./silverpeas assemble || (cat ../log/build-* && exit 1);   rm ../log/build-*;   touch .install; # buildkit
# Thu, 24 Dec 2026 22:33:41 GMT
EXPOSE map[8000/tcp:{} 9990/tcp:{}]
# Thu, 24 Dec 2026 22:33:41 GMT
VOLUME [/opt/silverpeas/log /opt/silverpeas/data /opt/silverpeas/properties /opt/silverpeas/xmlcomponents/workflows]
# Thu, 24 Dec 2026 22:33:41 GMT
CMD ["/opt/run.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a249f4ce12076cdad77351e2cefda0136d4adb0dfc118ea6046e6ba9d2ecec8a`  
		Last Modified: Thu, 24 Dec 2026 22:36:02 GMT  
		Size: 495.1 MB (495083730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb6bdcf88c96be814b9e4526f368b5b5e2fd59675995e929f7c593f8c149483`  
		Last Modified: Thu, 24 Dec 2026 22:35:43 GMT  
		Size: 4.0 MB (3994009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2374e53f055091bdfecace666b3539b0470da5aa27736ab682e04431f0e7b64`  
		Last Modified: Thu, 24 Dec 2026 22:35:44 GMT  
		Size: 7.1 MB (7146625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d595b9c2073e33d8f71aadf28e582fea05dc2b8a0667a07d6401e87a52daadf`  
		Last Modified: Thu, 24 Dec 2026 22:35:44 GMT  
		Size: 2.5 MB (2538616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:466c538bb8260080b379146ec2c5774c4ba09dd6865eeca1dd15f819624a2cb4`  
		Last Modified: Thu, 24 Dec 2026 22:35:45 GMT  
		Size: 235.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e662290b5f267214916c451a8661af70d0f8b84dd178d66a7aa772f7a4db888a`  
		Last Modified: Thu, 24 Dec 2026 22:35:45 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba1092c212c61d83738ad268bb005d95f4f5969c7d3f267833c5826e99b35453`  
		Last Modified: Thu, 24 Dec 2026 22:35:57 GMT  
		Size: 269.1 MB (269107067 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f32cb7c0c4b7929a1dc4dc6cf9ea78ec1570866707e9d1ad0f655420c8c6d30`  
		Last Modified: Thu, 24 Dec 2026 22:35:46 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fc9c3ccea6af9bf17dd2a3560bd2d8194f65641b44ba9c970398900a86aa078`  
		Last Modified: Thu, 24 Dec 2026 22:35:46 GMT  
		Size: 661.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55f42fef7a539699edadbe72378a30e1526edd89513a3b27d20e26078e41435e`  
		Last Modified: Thu, 24 Dec 2026 22:35:47 GMT  
		Size: 1.4 KB (1445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c3e6378fff79a3d85a2755c64ef4c2f50bd39a9d9497f683485c1c245bfabf1`  
		Last Modified: Thu, 24 Dec 2026 22:35:47 GMT  
		Size: 386.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edab12a0e3ca1fff73e608365f5e0a1963edb7236579f2f4e259d170ff23c4b8`  
		Last Modified: Thu, 24 Dec 2026 22:36:20 GMT  
		Size: 1.0 GB (1011392933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `silverpeas:latest` - unknown; unknown

```console
$ docker pull silverpeas@sha256:f73ddb1fa8a475f75b8df552dd883073e296f269563edee25b6c00fc02b8b005
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.5 MB (18483845 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2c71641dec5512978e6aeeabbff28eec9a78a9b185e9a1f10ca89e4ec50629c`

```dockerfile
```

-	Layers:
	-	`sha256:a51a1e544af4c9effd167495386648bafed49fedae6b17cb6cc41725a5c78ff6`  
		Last Modified: Thu, 24 Dec 2026 22:35:44 GMT  
		Size: 18.4 MB (18441031 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:493a3778a3884df3b4a0fe4103545887a56ba2811c3c9123b3c6024383173324`  
		Last Modified: Thu, 24 Dec 2026 22:35:44 GMT  
		Size: 42.8 KB (42814 bytes)  
		MIME: application/vnd.in-toto+json
