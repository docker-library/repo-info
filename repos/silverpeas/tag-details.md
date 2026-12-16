<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `silverpeas`

-	[`silverpeas:6.3`](#silverpeas63)
-	[`silverpeas:6.3.6`](#silverpeas636)
-	[`silverpeas:6.4.8`](#silverpeas648)
-	[`silverpeas:latest`](#silverpeaslatest)

## `silverpeas:6.3`

```console
$ docker pull silverpeas@sha256:38b160bc495a31e49916a97708068dafc4b875947982373789da86cbb6df1768
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `silverpeas:6.3` - linux; amd64

```console
$ docker pull silverpeas@sha256:e05754137b5e97d597c3615786f3fb2ebeec58fa76ff300be72686625a05a00e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.9 GB (1887683573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce0b8ff7e4ec48516af098830cb77929c9503a90fe19042de7dc5e37adeaf774`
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
# Wed, 16 Dec 2026 03:09:13 GMT
MAINTAINER Miguel Moquillon "miguel.moquillon@silverpeas.org"
# Wed, 16 Dec 2026 03:09:13 GMT
ENV TERM=xterm
# Wed, 16 Dec 2026 03:09:13 GMT
RUN apt-get update   && apt-get install -y tzdata   && apt-get install -y     apt-utils     iputils-ping     curl     wget     vim     locales     language-pack-en     language-pack-fr     procps     net-tools     zip     unzip     openjdk-11-jdk     ffmpeg     imagemagick     ghostscript     libreoffice     ure     gpgv   && rm -rf /var/lib/apt/lists/*   && update-ca-certificates -f # buildkit
# Wed, 16 Dec 2026 03:09:15 GMT
RUN wget -nc https://www.silverpeas.org/files/swftools-bin-0.9.2.zip   && echo 'd40bd091c84bde2872f2733a3c767b3a686c8e8477a3af3a96ef347cf05c5e43 *swftools-bin-0.9.2.zip' | sha256sum -   && unzip swftools-bin-0.9.2.zip -d /   && rm swftools-bin-0.9.2.zip # buildkit
# Wed, 16 Dec 2026 03:09:17 GMT
RUN wget -nc https://www.silverpeas.org/files/pdf2json-bin-0.68.zip   && echo 'eec849cdd75224f9d44c0999ed1fbe8764a773d8ab0cf7fff4bf922ab81c9f84 *pdf2json-bin-0.68.zip' | sha256sum -   && unzip pdf2json-bin-0.68.zip -d /   && rm pdf2json-bin-0.68.zip # buildkit
# Wed, 16 Dec 2026 03:09:17 GMT
ARG DEFAULT_LOCALE=en_US.UTF-8
# Wed, 16 Dec 2026 03:09:41 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen   && echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen   && echo "de_DE.UTF-8 UTF-8" >> /etc/locale.gen   && locale-gen   && update-locale LANG=${DEFAULT_LOCALE} LANGUAGE=${DEFAULT_LOCALE} LC_ALL=${DEFAULT_LOCALE} # buildkit
# Wed, 16 Dec 2026 03:09:41 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 03:09:41 GMT
ENV LANGUAGE=en_US.UTF-8
# Wed, 16 Dec 2026 03:09:41 GMT
ENV LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 03:09:41 GMT
ENV PING_ON=1
# Wed, 16 Dec 2026 03:09:42 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN { 		echo '#!/bin/sh'; 		echo 'set -e'; 		echo; 		echo 'dirname "$(dirname "$(readlink -f "$(which javac || which java)")")"'; 	} > /usr/local/bin/docker-java-home 	&& chmod +x /usr/local/bin/docker-java-home # buildkit
# Wed, 16 Dec 2026 03:09:42 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN ln -svT "/usr/lib/jvm/java-11-openjdk-$(dpkg --print-architecture)" /docker-java-home # buildkit
# Wed, 16 Dec 2026 03:09:42 GMT
ENV JAVA_HOME=/docker-java-home
# Wed, 16 Dec 2026 03:09:42 GMT
ENV SILVERPEAS_HOME=/opt/silverpeas
# Wed, 16 Dec 2026 03:09:42 GMT
ENV JBOSS_HOME=/opt/wildfly
# Wed, 16 Dec 2026 03:09:42 GMT
ENV SILVERPEAS_VERSION=6.3.6
# Wed, 16 Dec 2026 03:09:42 GMT
ENV WILDFLY_VERSION=26.1.1
# Wed, 16 Dec 2026 03:09:42 GMT
LABEL name=Silverpeas 6.3.6 description=Image to install and to run Silverpeas 6.3.6 vendor=Silverpeas version=6.3.6 build=2
# Wed, 16 Dec 2026 03:10:01 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc   && gpg --keyserver keys.openpgp.org --recv-keys 3F4657EF9C591F2FEA458FEBC19391EB3DF442B6   && gpg --batch --verify silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/wildfly-${WILDFLY_VERSION}.Final.zip   && unzip silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip -d /opt   && unzip wildfly-${WILDFLY_VERSION}.Final.zip -d /opt   && mv /opt/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?} /opt/silverpeas   && mv /opt/wildfly-${WILDFLY_VERSION}.Final /opt/wildfly   && rm *.zip   && mkdir -p /root/.m2 # buildkit
# Wed, 16 Dec 2026 03:10:01 GMT
COPY src/settings.xml /root/.m2/ # buildkit
# Wed, 16 Dec 2026 03:10:01 GMT
COPY src/silverpeas.gradle /opt/silverpeas/bin/ # buildkit
# Wed, 16 Dec 2026 03:10:01 GMT
WORKDIR /opt/silverpeas/bin
# Wed, 16 Dec 2026 03:10:01 GMT
COPY src/run.sh /opt/ # buildkit
# Wed, 16 Dec 2026 03:10:01 GMT
COPY src/converter.groovy /opt/silverpeas/configuration/silverpeas/ # buildkit
# Wed, 16 Dec 2026 03:11:23 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN sed -i -e "s/SILVERPEAS_VERSION/${SILVERPEAS_VERSION}/g" ${SILVERPEAS_HOME}/bin/silverpeas.gradle   && ./silverpeas construct   && rm ../log/build-*   && touch .install # buildkit
# Wed, 16 Dec 2026 03:11:23 GMT
EXPOSE map[8000/tcp:{} 9990/tcp:{}]
# Wed, 16 Dec 2026 03:11:23 GMT
VOLUME [/opt/silverpeas/log /opt/silverpeas/data /opt/silverpeas/properties /opt/silverpeas/xmlcomponents/workflows]
# Wed, 16 Dec 2026 03:11:23 GMT
CMD ["/opt/run.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f05844f2e36645d6db1b1ced0d4852a745cb6750eb4db94616aac1ecad462c8`  
		Last Modified: Wed, 16 Dec 2026 03:14:36 GMT  
		Size: 871.7 MB (871692607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b166d45654f43b5676d11f5c3044b1ecff21a7f48948607821a316f60a5451f3`  
		Last Modified: Wed, 16 Dec 2026 03:14:05 GMT  
		Size: 4.0 MB (3994013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5772f9fc6ed80dda8431933f2ff30d31ff878d2eeca833f662d401a9af347a2d`  
		Last Modified: Wed, 16 Dec 2026 03:14:05 GMT  
		Size: 7.1 MB (7146624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e00fb1faa812ff2c7b095186e2e28f5ca5418b3452c12a23954ba57de11b00f2`  
		Last Modified: Wed, 16 Dec 2026 03:14:05 GMT  
		Size: 2.5 MB (2538613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1781a1b6b0d7985db87c2772d7fa57d761729afa70ea3431e5f9d24c3bc4078e`  
		Last Modified: Wed, 16 Dec 2026 03:14:06 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8991f868e6e92b47b50377a66b68de4946ec7fe07dc15f7d17c5cb0553913c`  
		Last Modified: Wed, 16 Dec 2026 03:14:06 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a72b90afe786eb6cfdc4fe66b49e275bb9384d2958342b1b34fe99d7db80943c`  
		Last Modified: Wed, 16 Dec 2026 03:14:16 GMT  
		Size: 217.8 MB (217843308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cffc8e53634efb9f9e15fceeba5cc43df3e3004819cab96be435cc5b285ffefa`  
		Last Modified: Wed, 16 Dec 2026 03:14:08 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cab0b5a80013b3390d8fadf3a7484ee073d9666d7197f5dfe1832f610b236ade`  
		Last Modified: Wed, 16 Dec 2026 03:14:08 GMT  
		Size: 664.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23b5db9ed75e3b9b331be649d456efe1016cd497f17cd045c0ef5263511f6a45`  
		Last Modified: Wed, 16 Dec 2026 03:14:09 GMT  
		Size: 924.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698acb23d33641a272adf7313707438420af53cdabc6210e2905be3d604ec512`  
		Last Modified: Wed, 16 Dec 2026 03:14:09 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b41effd35d54af5e787dd5566c0dbfe1a1a40401c0ffd694b563bc82cd1532f`  
		Last Modified: Wed, 16 Dec 2026 03:14:37 GMT  
		Size: 754.6 MB (754588422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `silverpeas:6.3` - unknown; unknown

```console
$ docker pull silverpeas@sha256:99d6ef724660d34c1cbfec227884b639f7adcd1ee571bdd4203a2e7ff0af4df5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.7 MB (28737078 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74be85b50a3b5941da9f31309010c8518187594e88472830b6e11697f1a7d0a5`

```dockerfile
```

-	Layers:
	-	`sha256:6f95a7b2d7a0ba2a5394c54556a865aba662b93200ee1e8f44a7bc78e66b4f2b`  
		Last Modified: Wed, 16 Dec 2026 03:14:06 GMT  
		Size: 28.7 MB (28696076 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32322df3273e465dd1c22b07f0a5a3ed22e716cce71596e5bc2698685189fda4`  
		Last Modified: Wed, 16 Dec 2026 03:14:04 GMT  
		Size: 41.0 KB (41002 bytes)  
		MIME: application/vnd.in-toto+json

## `silverpeas:6.3.6`

```console
$ docker pull silverpeas@sha256:38b160bc495a31e49916a97708068dafc4b875947982373789da86cbb6df1768
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `silverpeas:6.3.6` - linux; amd64

```console
$ docker pull silverpeas@sha256:e05754137b5e97d597c3615786f3fb2ebeec58fa76ff300be72686625a05a00e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.9 GB (1887683573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce0b8ff7e4ec48516af098830cb77929c9503a90fe19042de7dc5e37adeaf774`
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
# Wed, 16 Dec 2026 03:09:13 GMT
MAINTAINER Miguel Moquillon "miguel.moquillon@silverpeas.org"
# Wed, 16 Dec 2026 03:09:13 GMT
ENV TERM=xterm
# Wed, 16 Dec 2026 03:09:13 GMT
RUN apt-get update   && apt-get install -y tzdata   && apt-get install -y     apt-utils     iputils-ping     curl     wget     vim     locales     language-pack-en     language-pack-fr     procps     net-tools     zip     unzip     openjdk-11-jdk     ffmpeg     imagemagick     ghostscript     libreoffice     ure     gpgv   && rm -rf /var/lib/apt/lists/*   && update-ca-certificates -f # buildkit
# Wed, 16 Dec 2026 03:09:15 GMT
RUN wget -nc https://www.silverpeas.org/files/swftools-bin-0.9.2.zip   && echo 'd40bd091c84bde2872f2733a3c767b3a686c8e8477a3af3a96ef347cf05c5e43 *swftools-bin-0.9.2.zip' | sha256sum -   && unzip swftools-bin-0.9.2.zip -d /   && rm swftools-bin-0.9.2.zip # buildkit
# Wed, 16 Dec 2026 03:09:17 GMT
RUN wget -nc https://www.silverpeas.org/files/pdf2json-bin-0.68.zip   && echo 'eec849cdd75224f9d44c0999ed1fbe8764a773d8ab0cf7fff4bf922ab81c9f84 *pdf2json-bin-0.68.zip' | sha256sum -   && unzip pdf2json-bin-0.68.zip -d /   && rm pdf2json-bin-0.68.zip # buildkit
# Wed, 16 Dec 2026 03:09:17 GMT
ARG DEFAULT_LOCALE=en_US.UTF-8
# Wed, 16 Dec 2026 03:09:41 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen   && echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen   && echo "de_DE.UTF-8 UTF-8" >> /etc/locale.gen   && locale-gen   && update-locale LANG=${DEFAULT_LOCALE} LANGUAGE=${DEFAULT_LOCALE} LC_ALL=${DEFAULT_LOCALE} # buildkit
# Wed, 16 Dec 2026 03:09:41 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 03:09:41 GMT
ENV LANGUAGE=en_US.UTF-8
# Wed, 16 Dec 2026 03:09:41 GMT
ENV LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 03:09:41 GMT
ENV PING_ON=1
# Wed, 16 Dec 2026 03:09:42 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN { 		echo '#!/bin/sh'; 		echo 'set -e'; 		echo; 		echo 'dirname "$(dirname "$(readlink -f "$(which javac || which java)")")"'; 	} > /usr/local/bin/docker-java-home 	&& chmod +x /usr/local/bin/docker-java-home # buildkit
# Wed, 16 Dec 2026 03:09:42 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN ln -svT "/usr/lib/jvm/java-11-openjdk-$(dpkg --print-architecture)" /docker-java-home # buildkit
# Wed, 16 Dec 2026 03:09:42 GMT
ENV JAVA_HOME=/docker-java-home
# Wed, 16 Dec 2026 03:09:42 GMT
ENV SILVERPEAS_HOME=/opt/silverpeas
# Wed, 16 Dec 2026 03:09:42 GMT
ENV JBOSS_HOME=/opt/wildfly
# Wed, 16 Dec 2026 03:09:42 GMT
ENV SILVERPEAS_VERSION=6.3.6
# Wed, 16 Dec 2026 03:09:42 GMT
ENV WILDFLY_VERSION=26.1.1
# Wed, 16 Dec 2026 03:09:42 GMT
LABEL name=Silverpeas 6.3.6 description=Image to install and to run Silverpeas 6.3.6 vendor=Silverpeas version=6.3.6 build=2
# Wed, 16 Dec 2026 03:10:01 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc   && gpg --keyserver keys.openpgp.org --recv-keys 3F4657EF9C591F2FEA458FEBC19391EB3DF442B6   && gpg --batch --verify silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/wildfly-${WILDFLY_VERSION}.Final.zip   && unzip silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip -d /opt   && unzip wildfly-${WILDFLY_VERSION}.Final.zip -d /opt   && mv /opt/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?} /opt/silverpeas   && mv /opt/wildfly-${WILDFLY_VERSION}.Final /opt/wildfly   && rm *.zip   && mkdir -p /root/.m2 # buildkit
# Wed, 16 Dec 2026 03:10:01 GMT
COPY src/settings.xml /root/.m2/ # buildkit
# Wed, 16 Dec 2026 03:10:01 GMT
COPY src/silverpeas.gradle /opt/silverpeas/bin/ # buildkit
# Wed, 16 Dec 2026 03:10:01 GMT
WORKDIR /opt/silverpeas/bin
# Wed, 16 Dec 2026 03:10:01 GMT
COPY src/run.sh /opt/ # buildkit
# Wed, 16 Dec 2026 03:10:01 GMT
COPY src/converter.groovy /opt/silverpeas/configuration/silverpeas/ # buildkit
# Wed, 16 Dec 2026 03:11:23 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN sed -i -e "s/SILVERPEAS_VERSION/${SILVERPEAS_VERSION}/g" ${SILVERPEAS_HOME}/bin/silverpeas.gradle   && ./silverpeas construct   && rm ../log/build-*   && touch .install # buildkit
# Wed, 16 Dec 2026 03:11:23 GMT
EXPOSE map[8000/tcp:{} 9990/tcp:{}]
# Wed, 16 Dec 2026 03:11:23 GMT
VOLUME [/opt/silverpeas/log /opt/silverpeas/data /opt/silverpeas/properties /opt/silverpeas/xmlcomponents/workflows]
# Wed, 16 Dec 2026 03:11:23 GMT
CMD ["/opt/run.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f05844f2e36645d6db1b1ced0d4852a745cb6750eb4db94616aac1ecad462c8`  
		Last Modified: Wed, 16 Dec 2026 03:14:36 GMT  
		Size: 871.7 MB (871692607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b166d45654f43b5676d11f5c3044b1ecff21a7f48948607821a316f60a5451f3`  
		Last Modified: Wed, 16 Dec 2026 03:14:05 GMT  
		Size: 4.0 MB (3994013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5772f9fc6ed80dda8431933f2ff30d31ff878d2eeca833f662d401a9af347a2d`  
		Last Modified: Wed, 16 Dec 2026 03:14:05 GMT  
		Size: 7.1 MB (7146624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e00fb1faa812ff2c7b095186e2e28f5ca5418b3452c12a23954ba57de11b00f2`  
		Last Modified: Wed, 16 Dec 2026 03:14:05 GMT  
		Size: 2.5 MB (2538613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1781a1b6b0d7985db87c2772d7fa57d761729afa70ea3431e5f9d24c3bc4078e`  
		Last Modified: Wed, 16 Dec 2026 03:14:06 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8991f868e6e92b47b50377a66b68de4946ec7fe07dc15f7d17c5cb0553913c`  
		Last Modified: Wed, 16 Dec 2026 03:14:06 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a72b90afe786eb6cfdc4fe66b49e275bb9384d2958342b1b34fe99d7db80943c`  
		Last Modified: Wed, 16 Dec 2026 03:14:16 GMT  
		Size: 217.8 MB (217843308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cffc8e53634efb9f9e15fceeba5cc43df3e3004819cab96be435cc5b285ffefa`  
		Last Modified: Wed, 16 Dec 2026 03:14:08 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cab0b5a80013b3390d8fadf3a7484ee073d9666d7197f5dfe1832f610b236ade`  
		Last Modified: Wed, 16 Dec 2026 03:14:08 GMT  
		Size: 664.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23b5db9ed75e3b9b331be649d456efe1016cd497f17cd045c0ef5263511f6a45`  
		Last Modified: Wed, 16 Dec 2026 03:14:09 GMT  
		Size: 924.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698acb23d33641a272adf7313707438420af53cdabc6210e2905be3d604ec512`  
		Last Modified: Wed, 16 Dec 2026 03:14:09 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b41effd35d54af5e787dd5566c0dbfe1a1a40401c0ffd694b563bc82cd1532f`  
		Last Modified: Wed, 16 Dec 2026 03:14:37 GMT  
		Size: 754.6 MB (754588422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `silverpeas:6.3.6` - unknown; unknown

```console
$ docker pull silverpeas@sha256:99d6ef724660d34c1cbfec227884b639f7adcd1ee571bdd4203a2e7ff0af4df5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.7 MB (28737078 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74be85b50a3b5941da9f31309010c8518187594e88472830b6e11697f1a7d0a5`

```dockerfile
```

-	Layers:
	-	`sha256:6f95a7b2d7a0ba2a5394c54556a865aba662b93200ee1e8f44a7bc78e66b4f2b`  
		Last Modified: Wed, 16 Dec 2026 03:14:06 GMT  
		Size: 28.7 MB (28696076 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32322df3273e465dd1c22b07f0a5a3ed22e716cce71596e5bc2698685189fda4`  
		Last Modified: Wed, 16 Dec 2026 03:14:04 GMT  
		Size: 41.0 KB (41002 bytes)  
		MIME: application/vnd.in-toto+json

## `silverpeas:6.4.8`

```console
$ docker pull silverpeas@sha256:43e91637e36a2ce33895889b57333e9075a336a71b5d8253812f900128c60a6a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `silverpeas:6.4.8` - linux; amd64

```console
$ docker pull silverpeas@sha256:7a45c5b7c91d85763d040755ee933ec25fd4d120fae64506431137d7bf70e26f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.8 GB (1819161338 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ca2f23f07dc665dfb17898f65d581e739c53c269159f270091e18837fbbab8f`
-	Default Command: `["\/opt\/run.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:35:34 GMT
MAINTAINER Miguel Moquillon "miguel.moquillon@silverpeas.org"
# Fri, 20 Nov 2026 03:35:34 GMT
ENV TERM=xterm
# Fri, 20 Nov 2026 03:35:34 GMT
RUN apt-get update   && apt-get install -y --no-install-recommends tzdata   && apt-get install -y --no-install-recommends     apt-utils     iputils-ping     curl     wget     vim     locales     language-pack-en     language-pack-fr     procps     net-tools     zip     unzip     openjdk-11-jdk     ffmpeg     imagemagick     ghostscript     libreoffice     ure     gpgv   && rm -rf /var/lib/apt/lists/*   && update-ca-certificates -f # buildkit
# Fri, 20 Nov 2026 03:35:55 GMT
RUN wget -nc https://www.silverpeas.org/files/swftools-bin-0.9.2.zip   && echo 'd40bd091c84bde2872f2733a3c767b3a686c8e8477a3af3a96ef347cf05c5e43 swftools-bin-0.9.2.zip' | sha256sum -c --status -   && unzip swftools-bin-0.9.2.zip -d /   && rm swftools-bin-0.9.2.zip # buildkit
# Fri, 20 Nov 2026 03:36:31 GMT
RUN wget -nc https://www.silverpeas.org/files/pdf2json-bin-0.68.zip   && echo 'eec849cdd75224f9d44c0999ed1fbe8764a773d8ab0cf7fff4bf922ab81c9f84 pdf2json-bin-0.68.zip' | sha256sum -c --status -   && unzip pdf2json-bin-0.68.zip -d /   && rm pdf2json-bin-0.68.zip # buildkit
# Fri, 20 Nov 2026 03:36:31 GMT
ARG DEFAULT_LOCALE=en_US.UTF-8
# Fri, 20 Nov 2026 03:36:53 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen   && echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen   && echo "de_DE.UTF-8 UTF-8" >> /etc/locale.gen   && locale-gen   && update-locale LANG=${DEFAULT_LOCALE} LANGUAGE=${DEFAULT_LOCALE} LC_ALL=${DEFAULT_LOCALE} # buildkit
# Fri, 20 Nov 2026 03:36:53 GMT
ENV LANG=en_US.UTF-8
# Fri, 20 Nov 2026 03:36:53 GMT
ENV LANGUAGE=en_US.UTF-8
# Fri, 20 Nov 2026 03:36:53 GMT
ENV LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 03:36:53 GMT
ENV PING_ON=1
# Fri, 20 Nov 2026 03:36:53 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN { 		echo '#!/bin/sh'; 		echo 'set -e'; 		echo; 		echo 'dirname "$(dirname "$(readlink -f "$(which javac || which java)")")"'; 	} > /usr/local/bin/docker-java-home 	&& chmod +x /usr/local/bin/docker-java-home # buildkit
# Fri, 20 Nov 2026 03:36:53 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN ln -svT "/usr/lib/jvm/java-11-openjdk-$(dpkg --print-architecture)" /docker-java-home # buildkit
# Fri, 20 Nov 2026 03:36:53 GMT
ENV JAVA_HOME=/docker-java-home
# Fri, 20 Nov 2026 03:36:53 GMT
ENV SILVERPEAS_HOME=/opt/silverpeas
# Fri, 20 Nov 2026 03:36:53 GMT
ENV JBOSS_HOME=/opt/wildfly
# Fri, 20 Nov 2026 03:36:53 GMT
ENV SILVERPEAS_VERSION=6.4.8
# Fri, 20 Nov 2026 03:36:53 GMT
ENV WILDFLY_VERSION=26.1.3
# Fri, 20 Nov 2026 03:36:53 GMT
LABEL name=Silverpeas 6.4.8 description=Image to install and to run Silverpeas 6.4.8 vendor=Silverpeas version=6.4.8 build=1
# Fri, 20 Nov 2026 03:47:32 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc   && gpg --keyserver keys.openpgp.org --recv-keys 3F4657EF9C591F2FEA458FEBC19391EB3DF442B6   && gpg --batch --verify silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/wildfly-${WILDFLY_VERSION}.Final.zip   && unzip silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip -d /opt   && unzip wildfly-${WILDFLY_VERSION}.Final.zip -d /opt   && mv /opt/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?} /opt/silverpeas   && mv /opt/wildfly-${WILDFLY_VERSION}.Final /opt/wildfly   && wget -nc https://www.silverpeas.org/files/oak-migrate.zip   && echo '87009e55520e74b5d2a386f4ebc843ee43cd1f25ca5138f342a94a31add3cfbd oak-migrate.zip' | sha256sum -c --status -   && mkdir -p /opt/oak-migration   && unzip oak-migrate.zip -d /opt/oak-migration/   && chmod +x /opt/oak-migration/oak-migrate.sh   && rm *.zip   && mkdir -p /root/.m2 # buildkit
# Fri, 20 Nov 2026 03:47:32 GMT
COPY src/settings.xml /root/.m2/ # buildkit
# Fri, 20 Nov 2026 03:47:32 GMT
COPY src/silverpeas.gradle /opt/silverpeas/bin/ # buildkit
# Fri, 20 Nov 2026 03:47:32 GMT
WORKDIR /opt/silverpeas/bin
# Fri, 20 Nov 2026 03:47:33 GMT
COPY src/run.sh /opt/ # buildkit
# Fri, 20 Nov 2026 03:47:33 GMT
COPY src/converter.groovy /opt/silverpeas/configuration/silverpeas/ # buildkit
# Fri, 20 Nov 2026 03:50:09 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN set -eux;   sed -i -e "s/SILVERPEAS_VERSION/${SILVERPEAS_VERSION}/g" ${SILVERPEAS_HOME}/bin/silverpeas.gradle;   echo "Construct Silverpeas ${SILVERPEAS_VERSION}";   ./silverpeas assemble || (cat ../log/build-* && exit 1);   rm ../log/build-*;   touch .install; # buildkit
# Fri, 20 Nov 2026 03:50:09 GMT
EXPOSE map[8000/tcp:{} 9990/tcp:{}]
# Fri, 20 Nov 2026 03:50:09 GMT
VOLUME [/opt/silverpeas/log /opt/silverpeas/data /opt/silverpeas/properties /opt/silverpeas/xmlcomponents/workflows]
# Fri, 20 Nov 2026 03:50:09 GMT
CMD ["/opt/run.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1992c4c8e581c949580c6e975d2c7c29c3f894ec7cbd08e610d1b6672b19720`  
		Last Modified: Fri, 20 Nov 2026 03:51:49 GMT  
		Size: 495.1 MB (495070759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fa6164d8cbca232f45cca6942132e58863e22b2e152d7064bafa8fb2596550c`  
		Last Modified: Fri, 20 Nov 2026 03:51:31 GMT  
		Size: 4.0 MB (3994018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87dfe6c33a434062a02b888649b24cc42a66bdf2b4178efae2dfbe8f1ca9e532`  
		Last Modified: Fri, 20 Nov 2026 03:51:32 GMT  
		Size: 7.1 MB (7146617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a63c07bb05f5489a0c47555b0d04e32310bb882b9e024c3825cfc2672bd2c971`  
		Last Modified: Fri, 20 Nov 2026 03:51:32 GMT  
		Size: 2.5 MB (2538616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdd01735d4ef2fcd3d379c6051924724e6c1127a52d9365733b6f5e32e2e0a5f`  
		Last Modified: Fri, 20 Nov 2026 03:51:33 GMT  
		Size: 236.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4650974a84f5f24da4fcfbf8816a0269aff5c28fa2c892af511f85107228d89e`  
		Last Modified: Fri, 20 Nov 2026 03:51:33 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3e1a622607bc93770c196900306ac6f5553b9aa819f5aadbd7ea756eb3dc516`  
		Last Modified: Fri, 20 Nov 2026 03:51:44 GMT  
		Size: 269.1 MB (269106960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:991e56a2bbe291d4fc843b25df948ec0e322edc2c0275252b24edb00524b4448`  
		Last Modified: Fri, 20 Nov 2026 03:51:34 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7035ebc07e5717a38f39a561e397b45f9e58e1ef6aa792343462d9d683022db`  
		Last Modified: Fri, 20 Nov 2026 03:51:34 GMT  
		Size: 660.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa3be004052f988282428da91e6152ee84cc1ac8824a3be05da0a3318bef5550`  
		Last Modified: Fri, 20 Nov 2026 03:51:35 GMT  
		Size: 1.4 KB (1450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ed943710f8c04bf5e7e737d9180dfd81a1a75c504b7dbfaa62b94ac1ccb3566`  
		Last Modified: Fri, 20 Nov 2026 03:51:35 GMT  
		Size: 387.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6319d4e75e5ee9e013cf7a7edc8ddd9b7a9582965aa66b06f9564747c59a27aa`  
		Last Modified: Fri, 20 Nov 2026 03:51:59 GMT  
		Size: 1.0 GB (1011231254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `silverpeas:6.4.8` - unknown; unknown

```console
$ docker pull silverpeas@sha256:438823935f7d5ffc5cd479a00b50adb144d842a4e83430aad3dbaf031bde756c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16637844 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76d9a6b8f2ed796d4399e555e140827a7b81ea8b5706cdd13f490b6b61942b56`

```dockerfile
```

-	Layers:
	-	`sha256:5ac69972cf631c063ec1510a7e20893f44c1cf0c97a50f2109000797185e1344`  
		Last Modified: Fri, 20 Nov 2026 03:51:32 GMT  
		Size: 16.6 MB (16595338 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4f0a3606f8e149406216f2410fc863216c9cb26d73d5d7edcaad39a6009e31e`  
		Last Modified: Fri, 20 Nov 2026 03:51:31 GMT  
		Size: 42.5 KB (42506 bytes)  
		MIME: application/vnd.in-toto+json

## `silverpeas:latest`

```console
$ docker pull silverpeas@sha256:43e91637e36a2ce33895889b57333e9075a336a71b5d8253812f900128c60a6a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `silverpeas:latest` - linux; amd64

```console
$ docker pull silverpeas@sha256:7a45c5b7c91d85763d040755ee933ec25fd4d120fae64506431137d7bf70e26f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.8 GB (1819161338 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ca2f23f07dc665dfb17898f65d581e739c53c269159f270091e18837fbbab8f`
-	Default Command: `["\/opt\/run.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:35:34 GMT
MAINTAINER Miguel Moquillon "miguel.moquillon@silverpeas.org"
# Fri, 20 Nov 2026 03:35:34 GMT
ENV TERM=xterm
# Fri, 20 Nov 2026 03:35:34 GMT
RUN apt-get update   && apt-get install -y --no-install-recommends tzdata   && apt-get install -y --no-install-recommends     apt-utils     iputils-ping     curl     wget     vim     locales     language-pack-en     language-pack-fr     procps     net-tools     zip     unzip     openjdk-11-jdk     ffmpeg     imagemagick     ghostscript     libreoffice     ure     gpgv   && rm -rf /var/lib/apt/lists/*   && update-ca-certificates -f # buildkit
# Fri, 20 Nov 2026 03:35:55 GMT
RUN wget -nc https://www.silverpeas.org/files/swftools-bin-0.9.2.zip   && echo 'd40bd091c84bde2872f2733a3c767b3a686c8e8477a3af3a96ef347cf05c5e43 swftools-bin-0.9.2.zip' | sha256sum -c --status -   && unzip swftools-bin-0.9.2.zip -d /   && rm swftools-bin-0.9.2.zip # buildkit
# Fri, 20 Nov 2026 03:36:31 GMT
RUN wget -nc https://www.silverpeas.org/files/pdf2json-bin-0.68.zip   && echo 'eec849cdd75224f9d44c0999ed1fbe8764a773d8ab0cf7fff4bf922ab81c9f84 pdf2json-bin-0.68.zip' | sha256sum -c --status -   && unzip pdf2json-bin-0.68.zip -d /   && rm pdf2json-bin-0.68.zip # buildkit
# Fri, 20 Nov 2026 03:36:31 GMT
ARG DEFAULT_LOCALE=en_US.UTF-8
# Fri, 20 Nov 2026 03:36:53 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen   && echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen   && echo "de_DE.UTF-8 UTF-8" >> /etc/locale.gen   && locale-gen   && update-locale LANG=${DEFAULT_LOCALE} LANGUAGE=${DEFAULT_LOCALE} LC_ALL=${DEFAULT_LOCALE} # buildkit
# Fri, 20 Nov 2026 03:36:53 GMT
ENV LANG=en_US.UTF-8
# Fri, 20 Nov 2026 03:36:53 GMT
ENV LANGUAGE=en_US.UTF-8
# Fri, 20 Nov 2026 03:36:53 GMT
ENV LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 03:36:53 GMT
ENV PING_ON=1
# Fri, 20 Nov 2026 03:36:53 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN { 		echo '#!/bin/sh'; 		echo 'set -e'; 		echo; 		echo 'dirname "$(dirname "$(readlink -f "$(which javac || which java)")")"'; 	} > /usr/local/bin/docker-java-home 	&& chmod +x /usr/local/bin/docker-java-home # buildkit
# Fri, 20 Nov 2026 03:36:53 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN ln -svT "/usr/lib/jvm/java-11-openjdk-$(dpkg --print-architecture)" /docker-java-home # buildkit
# Fri, 20 Nov 2026 03:36:53 GMT
ENV JAVA_HOME=/docker-java-home
# Fri, 20 Nov 2026 03:36:53 GMT
ENV SILVERPEAS_HOME=/opt/silverpeas
# Fri, 20 Nov 2026 03:36:53 GMT
ENV JBOSS_HOME=/opt/wildfly
# Fri, 20 Nov 2026 03:36:53 GMT
ENV SILVERPEAS_VERSION=6.4.8
# Fri, 20 Nov 2026 03:36:53 GMT
ENV WILDFLY_VERSION=26.1.3
# Fri, 20 Nov 2026 03:36:53 GMT
LABEL name=Silverpeas 6.4.8 description=Image to install and to run Silverpeas 6.4.8 vendor=Silverpeas version=6.4.8 build=1
# Fri, 20 Nov 2026 03:47:32 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc   && gpg --keyserver keys.openpgp.org --recv-keys 3F4657EF9C591F2FEA458FEBC19391EB3DF442B6   && gpg --batch --verify silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/wildfly-${WILDFLY_VERSION}.Final.zip   && unzip silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip -d /opt   && unzip wildfly-${WILDFLY_VERSION}.Final.zip -d /opt   && mv /opt/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?} /opt/silverpeas   && mv /opt/wildfly-${WILDFLY_VERSION}.Final /opt/wildfly   && wget -nc https://www.silverpeas.org/files/oak-migrate.zip   && echo '87009e55520e74b5d2a386f4ebc843ee43cd1f25ca5138f342a94a31add3cfbd oak-migrate.zip' | sha256sum -c --status -   && mkdir -p /opt/oak-migration   && unzip oak-migrate.zip -d /opt/oak-migration/   && chmod +x /opt/oak-migration/oak-migrate.sh   && rm *.zip   && mkdir -p /root/.m2 # buildkit
# Fri, 20 Nov 2026 03:47:32 GMT
COPY src/settings.xml /root/.m2/ # buildkit
# Fri, 20 Nov 2026 03:47:32 GMT
COPY src/silverpeas.gradle /opt/silverpeas/bin/ # buildkit
# Fri, 20 Nov 2026 03:47:32 GMT
WORKDIR /opt/silverpeas/bin
# Fri, 20 Nov 2026 03:47:33 GMT
COPY src/run.sh /opt/ # buildkit
# Fri, 20 Nov 2026 03:47:33 GMT
COPY src/converter.groovy /opt/silverpeas/configuration/silverpeas/ # buildkit
# Fri, 20 Nov 2026 03:50:09 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN set -eux;   sed -i -e "s/SILVERPEAS_VERSION/${SILVERPEAS_VERSION}/g" ${SILVERPEAS_HOME}/bin/silverpeas.gradle;   echo "Construct Silverpeas ${SILVERPEAS_VERSION}";   ./silverpeas assemble || (cat ../log/build-* && exit 1);   rm ../log/build-*;   touch .install; # buildkit
# Fri, 20 Nov 2026 03:50:09 GMT
EXPOSE map[8000/tcp:{} 9990/tcp:{}]
# Fri, 20 Nov 2026 03:50:09 GMT
VOLUME [/opt/silverpeas/log /opt/silverpeas/data /opt/silverpeas/properties /opt/silverpeas/xmlcomponents/workflows]
# Fri, 20 Nov 2026 03:50:09 GMT
CMD ["/opt/run.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1992c4c8e581c949580c6e975d2c7c29c3f894ec7cbd08e610d1b6672b19720`  
		Last Modified: Fri, 20 Nov 2026 03:51:49 GMT  
		Size: 495.1 MB (495070759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fa6164d8cbca232f45cca6942132e58863e22b2e152d7064bafa8fb2596550c`  
		Last Modified: Fri, 20 Nov 2026 03:51:31 GMT  
		Size: 4.0 MB (3994018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87dfe6c33a434062a02b888649b24cc42a66bdf2b4178efae2dfbe8f1ca9e532`  
		Last Modified: Fri, 20 Nov 2026 03:51:32 GMT  
		Size: 7.1 MB (7146617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a63c07bb05f5489a0c47555b0d04e32310bb882b9e024c3825cfc2672bd2c971`  
		Last Modified: Fri, 20 Nov 2026 03:51:32 GMT  
		Size: 2.5 MB (2538616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdd01735d4ef2fcd3d379c6051924724e6c1127a52d9365733b6f5e32e2e0a5f`  
		Last Modified: Fri, 20 Nov 2026 03:51:33 GMT  
		Size: 236.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4650974a84f5f24da4fcfbf8816a0269aff5c28fa2c892af511f85107228d89e`  
		Last Modified: Fri, 20 Nov 2026 03:51:33 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3e1a622607bc93770c196900306ac6f5553b9aa819f5aadbd7ea756eb3dc516`  
		Last Modified: Fri, 20 Nov 2026 03:51:44 GMT  
		Size: 269.1 MB (269106960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:991e56a2bbe291d4fc843b25df948ec0e322edc2c0275252b24edb00524b4448`  
		Last Modified: Fri, 20 Nov 2026 03:51:34 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7035ebc07e5717a38f39a561e397b45f9e58e1ef6aa792343462d9d683022db`  
		Last Modified: Fri, 20 Nov 2026 03:51:34 GMT  
		Size: 660.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa3be004052f988282428da91e6152ee84cc1ac8824a3be05da0a3318bef5550`  
		Last Modified: Fri, 20 Nov 2026 03:51:35 GMT  
		Size: 1.4 KB (1450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ed943710f8c04bf5e7e737d9180dfd81a1a75c504b7dbfaa62b94ac1ccb3566`  
		Last Modified: Fri, 20 Nov 2026 03:51:35 GMT  
		Size: 387.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6319d4e75e5ee9e013cf7a7edc8ddd9b7a9582965aa66b06f9564747c59a27aa`  
		Last Modified: Fri, 20 Nov 2026 03:51:59 GMT  
		Size: 1.0 GB (1011231254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `silverpeas:latest` - unknown; unknown

```console
$ docker pull silverpeas@sha256:438823935f7d5ffc5cd479a00b50adb144d842a4e83430aad3dbaf031bde756c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16637844 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76d9a6b8f2ed796d4399e555e140827a7b81ea8b5706cdd13f490b6b61942b56`

```dockerfile
```

-	Layers:
	-	`sha256:5ac69972cf631c063ec1510a7e20893f44c1cf0c97a50f2109000797185e1344`  
		Last Modified: Fri, 20 Nov 2026 03:51:32 GMT  
		Size: 16.6 MB (16595338 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4f0a3606f8e149406216f2410fc863216c9cb26d73d5d7edcaad39a6009e31e`  
		Last Modified: Fri, 20 Nov 2026 03:51:31 GMT  
		Size: 42.5 KB (42506 bytes)  
		MIME: application/vnd.in-toto+json
