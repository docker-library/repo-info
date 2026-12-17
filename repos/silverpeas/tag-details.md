<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `silverpeas`

-	[`silverpeas:6.3`](#silverpeas63)
-	[`silverpeas:6.3.6`](#silverpeas636)
-	[`silverpeas:6.4`](#silverpeas64)
-	[`silverpeas:6.4.9`](#silverpeas649)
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

## `silverpeas:6.4`

```console
$ docker pull silverpeas@sha256:5aea9d6a45f59b51aa92e0541674fa26e9cb3adedac7106d08b1ae4e44abc7cc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `silverpeas:6.4` - linux; amd64

```console
$ docker pull silverpeas@sha256:a4d393df0561858e84c4de05b6f9af67ee2ef7816d5c8e7bc0639a22ce4c851d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.8 GB (1819126416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc168e67530a7e3a1e665994afba33265f7d6334a38e603e0ede3970a12e0d5a`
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
# Thu, 17 Dec 2026 00:41:44 GMT
MAINTAINER Miguel Moquillon "miguel.moquillon@silverpeas.org"
# Thu, 17 Dec 2026 00:41:44 GMT
ENV TERM=xterm
# Thu, 17 Dec 2026 00:41:44 GMT
RUN apt-get update   && apt-get install -y --no-install-recommends tzdata   && apt-get install -y --no-install-recommends     apt-utils     iputils-ping     curl     wget     vim     locales     language-pack-en     language-pack-fr     procps     net-tools     zip     unzip     openjdk-11-jdk     ffmpeg     imagemagick     ghostscript     libreoffice     ure     gpgv   && rm -rf /var/lib/apt/lists/*   && update-ca-certificates -f # buildkit
# Thu, 17 Dec 2026 00:41:46 GMT
RUN wget -nc https://www.silverpeas.org/files/swftools-bin-0.9.2.zip   && echo 'd40bd091c84bde2872f2733a3c767b3a686c8e8477a3af3a96ef347cf05c5e43 swftools-bin-0.9.2.zip' | sha256sum -c --status -   && unzip swftools-bin-0.9.2.zip -d /   && rm swftools-bin-0.9.2.zip # buildkit
# Thu, 17 Dec 2026 00:41:49 GMT
RUN wget -nc https://www.silverpeas.org/files/pdf2json-bin-0.68.zip   && echo 'eec849cdd75224f9d44c0999ed1fbe8764a773d8ab0cf7fff4bf922ab81c9f84 pdf2json-bin-0.68.zip' | sha256sum -c --status -   && unzip pdf2json-bin-0.68.zip -d /   && rm pdf2json-bin-0.68.zip # buildkit
# Thu, 17 Dec 2026 00:41:49 GMT
ARG DEFAULT_LOCALE=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen   && echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen   && echo "de_DE.UTF-8 UTF-8" >> /etc/locale.gen   && locale-gen   && update-locale LANG=${DEFAULT_LOCALE} LANGUAGE=${DEFAULT_LOCALE} LC_ALL=${DEFAULT_LOCALE} # buildkit
# Thu, 17 Dec 2026 00:42:12 GMT
ENV LANG=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
ENV LANGUAGE=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
ENV LC_ALL=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
ENV PING_ON=1
# Thu, 17 Dec 2026 00:42:12 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN { 		echo '#!/bin/sh'; 		echo 'set -e'; 		echo; 		echo 'dirname "$(dirname "$(readlink -f "$(which javac || which java)")")"'; 	} > /usr/local/bin/docker-java-home 	&& chmod +x /usr/local/bin/docker-java-home # buildkit
# Thu, 17 Dec 2026 00:42:12 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN ln -svT "/usr/lib/jvm/java-11-openjdk-$(dpkg --print-architecture)" /docker-java-home # buildkit
# Thu, 17 Dec 2026 00:42:12 GMT
ENV JAVA_HOME=/docker-java-home
# Thu, 17 Dec 2026 00:42:12 GMT
ENV SILVERPEAS_HOME=/opt/silverpeas
# Thu, 17 Dec 2026 00:42:12 GMT
ENV JBOSS_HOME=/opt/wildfly
# Thu, 17 Dec 2026 00:42:12 GMT
ENV SILVERPEAS_VERSION=6.4.9
# Thu, 17 Dec 2026 00:42:12 GMT
ENV WILDFLY_VERSION=26.1.3
# Thu, 17 Dec 2026 00:42:12 GMT
LABEL name=Silverpeas 6.4.9 description=Image to install and to run Silverpeas 6.4.9 vendor=Silverpeas version=6.4.9 build=1
# Thu, 17 Dec 2026 00:42:36 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc   && gpg --keyserver keys.openpgp.org --recv-keys 3F4657EF9C591F2FEA458FEBC19391EB3DF442B6   && gpg --batch --verify silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/wildfly-${WILDFLY_VERSION}.Final.zip   && unzip silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip -d /opt   && unzip wildfly-${WILDFLY_VERSION}.Final.zip -d /opt   && mv /opt/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?} /opt/silverpeas   && mv /opt/wildfly-${WILDFLY_VERSION}.Final /opt/wildfly   && wget -nc https://www.silverpeas.org/files/oak-migrate.zip   && echo '87009e55520e74b5d2a386f4ebc843ee43cd1f25ca5138f342a94a31add3cfbd oak-migrate.zip' | sha256sum -c --status -   && mkdir -p /opt/oak-migration   && unzip oak-migrate.zip -d /opt/oak-migration/   && chmod +x /opt/oak-migration/oak-migrate.sh   && rm *.zip   && mkdir -p /root/.m2 # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/settings.xml /root/.m2/ # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/silverpeas.gradle /opt/silverpeas/bin/ # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
WORKDIR /opt/silverpeas/bin
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/run.sh /opt/ # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/converter.groovy /opt/silverpeas/configuration/silverpeas/ # buildkit
# Thu, 17 Dec 2026 00:43:56 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN set -eux;   sed -i -e "s/SILVERPEAS_VERSION/${SILVERPEAS_VERSION}/g" ${SILVERPEAS_HOME}/bin/silverpeas.gradle;   echo "Construct Silverpeas ${SILVERPEAS_VERSION}";   ./silverpeas assemble || (cat ../log/build-* && exit 1);   rm ../log/build-*;   touch .install; # buildkit
# Thu, 17 Dec 2026 00:43:56 GMT
EXPOSE map[8000/tcp:{} 9990/tcp:{}]
# Thu, 17 Dec 2026 00:43:56 GMT
VOLUME [/opt/silverpeas/log /opt/silverpeas/data /opt/silverpeas/properties /opt/silverpeas/xmlcomponents/workflows]
# Thu, 17 Dec 2026 00:43:56 GMT
CMD ["/opt/run.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a718410abf87ee59d6eb2670b4cb0c417fe006f5d2c4799b2a164a9c1972e81e`  
		Last Modified: Thu, 17 Dec 2026 00:46:16 GMT  
		Size: 495.1 MB (495065533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff8728fa6cb2b98b763d20b6414d199a2ceeea631a1462a7378b6f095202a62a`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 4.0 MB (3994017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1258c4484e5cb41f131edb1cf41afbe4f6c00d0c38d29d587f60469d6907bfe`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 7.1 MB (7146627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:077682e42f158d1280a0dc7274ffeadc39842d4dba800a276f1f0dd53ce97927`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 2.5 MB (2538617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c5909602b6f9047fe0869e03a34e1167d55aebadfa3cff22bf1c765b4d7b260`  
		Last Modified: Thu, 17 Dec 2026 00:46:00 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29ebd2a488075bb1a1420e05d0bf355ee414e3b36a582d76e61413c74555cec`  
		Last Modified: Thu, 17 Dec 2026 00:46:00 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcb92f01f882659aa178d409151d3fdbe52a8d5a3284fdb8b1705ca45e716306`  
		Last Modified: Thu, 17 Dec 2026 00:46:12 GMT  
		Size: 269.1 MB (269107080 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ecf35800558c3f4a81304ed6823394efab78be7784cb448eb0b29a6f1dac60f`  
		Last Modified: Thu, 17 Dec 2026 00:46:02 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7df2c35e8fd4711c3ceedaa852526028f138c15124ead86aa08f779de4c1cd7`  
		Last Modified: Thu, 17 Dec 2026 00:46:02 GMT  
		Size: 662.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9985ff93296015c406649c1d5c6133ff0e1c66ead32afe71fafd6f8ffb726fd6`  
		Last Modified: Thu, 17 Dec 2026 00:46:03 GMT  
		Size: 1.4 KB (1448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66b32bad455b3dee030a4469574460920251be0991e54c78eeaf4f16e529dab3`  
		Last Modified: Thu, 17 Dec 2026 00:46:03 GMT  
		Size: 384.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cfc2979c6d71a77fef65726723fc14157fa0412b7a50c0477ec3879f1cd85db`  
		Last Modified: Thu, 17 Dec 2026 00:46:32 GMT  
		Size: 1.0 GB (1011394040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `silverpeas:6.4` - unknown; unknown

```console
$ docker pull silverpeas@sha256:cd9cd2303fe907fe10ef12bbdce511597b9e9b07e6a6f2e456a0e095d1f8be85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.5 MB (18480790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87005a2af1727dc8016cbbd85dac2a0a2f7c76f6e6f84de06a6d74602e36486d`

```dockerfile
```

-	Layers:
	-	`sha256:f683a797a4a98c7748c7ec5785857a3f68ec75b525159ca10efb9413e579cfc0`  
		Last Modified: Thu, 17 Dec 2026 00:46:00 GMT  
		Size: 18.4 MB (18437985 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c12c7558db0f42683ce301dd0e0a1a2544ac3091b075939ada9ff3eadb321aa`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 42.8 KB (42805 bytes)  
		MIME: application/vnd.in-toto+json

## `silverpeas:6.4.9`

```console
$ docker pull silverpeas@sha256:5aea9d6a45f59b51aa92e0541674fa26e9cb3adedac7106d08b1ae4e44abc7cc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `silverpeas:6.4.9` - linux; amd64

```console
$ docker pull silverpeas@sha256:a4d393df0561858e84c4de05b6f9af67ee2ef7816d5c8e7bc0639a22ce4c851d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.8 GB (1819126416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc168e67530a7e3a1e665994afba33265f7d6334a38e603e0ede3970a12e0d5a`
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
# Thu, 17 Dec 2026 00:41:44 GMT
MAINTAINER Miguel Moquillon "miguel.moquillon@silverpeas.org"
# Thu, 17 Dec 2026 00:41:44 GMT
ENV TERM=xterm
# Thu, 17 Dec 2026 00:41:44 GMT
RUN apt-get update   && apt-get install -y --no-install-recommends tzdata   && apt-get install -y --no-install-recommends     apt-utils     iputils-ping     curl     wget     vim     locales     language-pack-en     language-pack-fr     procps     net-tools     zip     unzip     openjdk-11-jdk     ffmpeg     imagemagick     ghostscript     libreoffice     ure     gpgv   && rm -rf /var/lib/apt/lists/*   && update-ca-certificates -f # buildkit
# Thu, 17 Dec 2026 00:41:46 GMT
RUN wget -nc https://www.silverpeas.org/files/swftools-bin-0.9.2.zip   && echo 'd40bd091c84bde2872f2733a3c767b3a686c8e8477a3af3a96ef347cf05c5e43 swftools-bin-0.9.2.zip' | sha256sum -c --status -   && unzip swftools-bin-0.9.2.zip -d /   && rm swftools-bin-0.9.2.zip # buildkit
# Thu, 17 Dec 2026 00:41:49 GMT
RUN wget -nc https://www.silverpeas.org/files/pdf2json-bin-0.68.zip   && echo 'eec849cdd75224f9d44c0999ed1fbe8764a773d8ab0cf7fff4bf922ab81c9f84 pdf2json-bin-0.68.zip' | sha256sum -c --status -   && unzip pdf2json-bin-0.68.zip -d /   && rm pdf2json-bin-0.68.zip # buildkit
# Thu, 17 Dec 2026 00:41:49 GMT
ARG DEFAULT_LOCALE=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen   && echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen   && echo "de_DE.UTF-8 UTF-8" >> /etc/locale.gen   && locale-gen   && update-locale LANG=${DEFAULT_LOCALE} LANGUAGE=${DEFAULT_LOCALE} LC_ALL=${DEFAULT_LOCALE} # buildkit
# Thu, 17 Dec 2026 00:42:12 GMT
ENV LANG=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
ENV LANGUAGE=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
ENV LC_ALL=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
ENV PING_ON=1
# Thu, 17 Dec 2026 00:42:12 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN { 		echo '#!/bin/sh'; 		echo 'set -e'; 		echo; 		echo 'dirname "$(dirname "$(readlink -f "$(which javac || which java)")")"'; 	} > /usr/local/bin/docker-java-home 	&& chmod +x /usr/local/bin/docker-java-home # buildkit
# Thu, 17 Dec 2026 00:42:12 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN ln -svT "/usr/lib/jvm/java-11-openjdk-$(dpkg --print-architecture)" /docker-java-home # buildkit
# Thu, 17 Dec 2026 00:42:12 GMT
ENV JAVA_HOME=/docker-java-home
# Thu, 17 Dec 2026 00:42:12 GMT
ENV SILVERPEAS_HOME=/opt/silverpeas
# Thu, 17 Dec 2026 00:42:12 GMT
ENV JBOSS_HOME=/opt/wildfly
# Thu, 17 Dec 2026 00:42:12 GMT
ENV SILVERPEAS_VERSION=6.4.9
# Thu, 17 Dec 2026 00:42:12 GMT
ENV WILDFLY_VERSION=26.1.3
# Thu, 17 Dec 2026 00:42:12 GMT
LABEL name=Silverpeas 6.4.9 description=Image to install and to run Silverpeas 6.4.9 vendor=Silverpeas version=6.4.9 build=1
# Thu, 17 Dec 2026 00:42:36 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc   && gpg --keyserver keys.openpgp.org --recv-keys 3F4657EF9C591F2FEA458FEBC19391EB3DF442B6   && gpg --batch --verify silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/wildfly-${WILDFLY_VERSION}.Final.zip   && unzip silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip -d /opt   && unzip wildfly-${WILDFLY_VERSION}.Final.zip -d /opt   && mv /opt/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?} /opt/silverpeas   && mv /opt/wildfly-${WILDFLY_VERSION}.Final /opt/wildfly   && wget -nc https://www.silverpeas.org/files/oak-migrate.zip   && echo '87009e55520e74b5d2a386f4ebc843ee43cd1f25ca5138f342a94a31add3cfbd oak-migrate.zip' | sha256sum -c --status -   && mkdir -p /opt/oak-migration   && unzip oak-migrate.zip -d /opt/oak-migration/   && chmod +x /opt/oak-migration/oak-migrate.sh   && rm *.zip   && mkdir -p /root/.m2 # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/settings.xml /root/.m2/ # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/silverpeas.gradle /opt/silverpeas/bin/ # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
WORKDIR /opt/silverpeas/bin
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/run.sh /opt/ # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/converter.groovy /opt/silverpeas/configuration/silverpeas/ # buildkit
# Thu, 17 Dec 2026 00:43:56 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN set -eux;   sed -i -e "s/SILVERPEAS_VERSION/${SILVERPEAS_VERSION}/g" ${SILVERPEAS_HOME}/bin/silverpeas.gradle;   echo "Construct Silverpeas ${SILVERPEAS_VERSION}";   ./silverpeas assemble || (cat ../log/build-* && exit 1);   rm ../log/build-*;   touch .install; # buildkit
# Thu, 17 Dec 2026 00:43:56 GMT
EXPOSE map[8000/tcp:{} 9990/tcp:{}]
# Thu, 17 Dec 2026 00:43:56 GMT
VOLUME [/opt/silverpeas/log /opt/silverpeas/data /opt/silverpeas/properties /opt/silverpeas/xmlcomponents/workflows]
# Thu, 17 Dec 2026 00:43:56 GMT
CMD ["/opt/run.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a718410abf87ee59d6eb2670b4cb0c417fe006f5d2c4799b2a164a9c1972e81e`  
		Last Modified: Thu, 17 Dec 2026 00:46:16 GMT  
		Size: 495.1 MB (495065533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff8728fa6cb2b98b763d20b6414d199a2ceeea631a1462a7378b6f095202a62a`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 4.0 MB (3994017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1258c4484e5cb41f131edb1cf41afbe4f6c00d0c38d29d587f60469d6907bfe`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 7.1 MB (7146627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:077682e42f158d1280a0dc7274ffeadc39842d4dba800a276f1f0dd53ce97927`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 2.5 MB (2538617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c5909602b6f9047fe0869e03a34e1167d55aebadfa3cff22bf1c765b4d7b260`  
		Last Modified: Thu, 17 Dec 2026 00:46:00 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29ebd2a488075bb1a1420e05d0bf355ee414e3b36a582d76e61413c74555cec`  
		Last Modified: Thu, 17 Dec 2026 00:46:00 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcb92f01f882659aa178d409151d3fdbe52a8d5a3284fdb8b1705ca45e716306`  
		Last Modified: Thu, 17 Dec 2026 00:46:12 GMT  
		Size: 269.1 MB (269107080 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ecf35800558c3f4a81304ed6823394efab78be7784cb448eb0b29a6f1dac60f`  
		Last Modified: Thu, 17 Dec 2026 00:46:02 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7df2c35e8fd4711c3ceedaa852526028f138c15124ead86aa08f779de4c1cd7`  
		Last Modified: Thu, 17 Dec 2026 00:46:02 GMT  
		Size: 662.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9985ff93296015c406649c1d5c6133ff0e1c66ead32afe71fafd6f8ffb726fd6`  
		Last Modified: Thu, 17 Dec 2026 00:46:03 GMT  
		Size: 1.4 KB (1448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66b32bad455b3dee030a4469574460920251be0991e54c78eeaf4f16e529dab3`  
		Last Modified: Thu, 17 Dec 2026 00:46:03 GMT  
		Size: 384.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cfc2979c6d71a77fef65726723fc14157fa0412b7a50c0477ec3879f1cd85db`  
		Last Modified: Thu, 17 Dec 2026 00:46:32 GMT  
		Size: 1.0 GB (1011394040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `silverpeas:6.4.9` - unknown; unknown

```console
$ docker pull silverpeas@sha256:cd9cd2303fe907fe10ef12bbdce511597b9e9b07e6a6f2e456a0e095d1f8be85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.5 MB (18480790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87005a2af1727dc8016cbbd85dac2a0a2f7c76f6e6f84de06a6d74602e36486d`

```dockerfile
```

-	Layers:
	-	`sha256:f683a797a4a98c7748c7ec5785857a3f68ec75b525159ca10efb9413e579cfc0`  
		Last Modified: Thu, 17 Dec 2026 00:46:00 GMT  
		Size: 18.4 MB (18437985 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c12c7558db0f42683ce301dd0e0a1a2544ac3091b075939ada9ff3eadb321aa`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 42.8 KB (42805 bytes)  
		MIME: application/vnd.in-toto+json

## `silverpeas:latest`

```console
$ docker pull silverpeas@sha256:5aea9d6a45f59b51aa92e0541674fa26e9cb3adedac7106d08b1ae4e44abc7cc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `silverpeas:latest` - linux; amd64

```console
$ docker pull silverpeas@sha256:a4d393df0561858e84c4de05b6f9af67ee2ef7816d5c8e7bc0639a22ce4c851d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.8 GB (1819126416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc168e67530a7e3a1e665994afba33265f7d6334a38e603e0ede3970a12e0d5a`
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
# Thu, 17 Dec 2026 00:41:44 GMT
MAINTAINER Miguel Moquillon "miguel.moquillon@silverpeas.org"
# Thu, 17 Dec 2026 00:41:44 GMT
ENV TERM=xterm
# Thu, 17 Dec 2026 00:41:44 GMT
RUN apt-get update   && apt-get install -y --no-install-recommends tzdata   && apt-get install -y --no-install-recommends     apt-utils     iputils-ping     curl     wget     vim     locales     language-pack-en     language-pack-fr     procps     net-tools     zip     unzip     openjdk-11-jdk     ffmpeg     imagemagick     ghostscript     libreoffice     ure     gpgv   && rm -rf /var/lib/apt/lists/*   && update-ca-certificates -f # buildkit
# Thu, 17 Dec 2026 00:41:46 GMT
RUN wget -nc https://www.silverpeas.org/files/swftools-bin-0.9.2.zip   && echo 'd40bd091c84bde2872f2733a3c767b3a686c8e8477a3af3a96ef347cf05c5e43 swftools-bin-0.9.2.zip' | sha256sum -c --status -   && unzip swftools-bin-0.9.2.zip -d /   && rm swftools-bin-0.9.2.zip # buildkit
# Thu, 17 Dec 2026 00:41:49 GMT
RUN wget -nc https://www.silverpeas.org/files/pdf2json-bin-0.68.zip   && echo 'eec849cdd75224f9d44c0999ed1fbe8764a773d8ab0cf7fff4bf922ab81c9f84 pdf2json-bin-0.68.zip' | sha256sum -c --status -   && unzip pdf2json-bin-0.68.zip -d /   && rm pdf2json-bin-0.68.zip # buildkit
# Thu, 17 Dec 2026 00:41:49 GMT
ARG DEFAULT_LOCALE=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen   && echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen   && echo "de_DE.UTF-8 UTF-8" >> /etc/locale.gen   && locale-gen   && update-locale LANG=${DEFAULT_LOCALE} LANGUAGE=${DEFAULT_LOCALE} LC_ALL=${DEFAULT_LOCALE} # buildkit
# Thu, 17 Dec 2026 00:42:12 GMT
ENV LANG=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
ENV LANGUAGE=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
ENV LC_ALL=en_US.UTF-8
# Thu, 17 Dec 2026 00:42:12 GMT
ENV PING_ON=1
# Thu, 17 Dec 2026 00:42:12 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN { 		echo '#!/bin/sh'; 		echo 'set -e'; 		echo; 		echo 'dirname "$(dirname "$(readlink -f "$(which javac || which java)")")"'; 	} > /usr/local/bin/docker-java-home 	&& chmod +x /usr/local/bin/docker-java-home # buildkit
# Thu, 17 Dec 2026 00:42:12 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN ln -svT "/usr/lib/jvm/java-11-openjdk-$(dpkg --print-architecture)" /docker-java-home # buildkit
# Thu, 17 Dec 2026 00:42:12 GMT
ENV JAVA_HOME=/docker-java-home
# Thu, 17 Dec 2026 00:42:12 GMT
ENV SILVERPEAS_HOME=/opt/silverpeas
# Thu, 17 Dec 2026 00:42:12 GMT
ENV JBOSS_HOME=/opt/wildfly
# Thu, 17 Dec 2026 00:42:12 GMT
ENV SILVERPEAS_VERSION=6.4.9
# Thu, 17 Dec 2026 00:42:12 GMT
ENV WILDFLY_VERSION=26.1.3
# Thu, 17 Dec 2026 00:42:12 GMT
LABEL name=Silverpeas 6.4.9 description=Image to install and to run Silverpeas 6.4.9 vendor=Silverpeas version=6.4.9 build=1
# Thu, 17 Dec 2026 00:42:36 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc   && gpg --keyserver keys.openpgp.org --recv-keys 3F4657EF9C591F2FEA458FEBC19391EB3DF442B6   && gpg --batch --verify silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip.asc silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip   && wget -nc https://www.silverpeas.org/files/wildfly-${WILDFLY_VERSION}.Final.zip   && unzip silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?}.zip -d /opt   && unzip wildfly-${WILDFLY_VERSION}.Final.zip -d /opt   && mv /opt/silverpeas-${SILVERPEAS_VERSION}-wildfly${WILDFLY_VERSION%.?.?} /opt/silverpeas   && mv /opt/wildfly-${WILDFLY_VERSION}.Final /opt/wildfly   && wget -nc https://www.silverpeas.org/files/oak-migrate.zip   && echo '87009e55520e74b5d2a386f4ebc843ee43cd1f25ca5138f342a94a31add3cfbd oak-migrate.zip' | sha256sum -c --status -   && mkdir -p /opt/oak-migration   && unzip oak-migrate.zip -d /opt/oak-migration/   && chmod +x /opt/oak-migration/oak-migrate.sh   && rm *.zip   && mkdir -p /root/.m2 # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/settings.xml /root/.m2/ # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/silverpeas.gradle /opt/silverpeas/bin/ # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
WORKDIR /opt/silverpeas/bin
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/run.sh /opt/ # buildkit
# Thu, 17 Dec 2026 00:42:36 GMT
COPY src/converter.groovy /opt/silverpeas/configuration/silverpeas/ # buildkit
# Thu, 17 Dec 2026 00:43:56 GMT
# ARGS: DEFAULT_LOCALE=en_US.UTF-8
RUN set -eux;   sed -i -e "s/SILVERPEAS_VERSION/${SILVERPEAS_VERSION}/g" ${SILVERPEAS_HOME}/bin/silverpeas.gradle;   echo "Construct Silverpeas ${SILVERPEAS_VERSION}";   ./silverpeas assemble || (cat ../log/build-* && exit 1);   rm ../log/build-*;   touch .install; # buildkit
# Thu, 17 Dec 2026 00:43:56 GMT
EXPOSE map[8000/tcp:{} 9990/tcp:{}]
# Thu, 17 Dec 2026 00:43:56 GMT
VOLUME [/opt/silverpeas/log /opt/silverpeas/data /opt/silverpeas/properties /opt/silverpeas/xmlcomponents/workflows]
# Thu, 17 Dec 2026 00:43:56 GMT
CMD ["/opt/run.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a718410abf87ee59d6eb2670b4cb0c417fe006f5d2c4799b2a164a9c1972e81e`  
		Last Modified: Thu, 17 Dec 2026 00:46:16 GMT  
		Size: 495.1 MB (495065533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff8728fa6cb2b98b763d20b6414d199a2ceeea631a1462a7378b6f095202a62a`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 4.0 MB (3994017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1258c4484e5cb41f131edb1cf41afbe4f6c00d0c38d29d587f60469d6907bfe`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 7.1 MB (7146627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:077682e42f158d1280a0dc7274ffeadc39842d4dba800a276f1f0dd53ce97927`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 2.5 MB (2538617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c5909602b6f9047fe0869e03a34e1167d55aebadfa3cff22bf1c765b4d7b260`  
		Last Modified: Thu, 17 Dec 2026 00:46:00 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29ebd2a488075bb1a1420e05d0bf355ee414e3b36a582d76e61413c74555cec`  
		Last Modified: Thu, 17 Dec 2026 00:46:00 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcb92f01f882659aa178d409151d3fdbe52a8d5a3284fdb8b1705ca45e716306`  
		Last Modified: Thu, 17 Dec 2026 00:46:12 GMT  
		Size: 269.1 MB (269107080 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ecf35800558c3f4a81304ed6823394efab78be7784cb448eb0b29a6f1dac60f`  
		Last Modified: Thu, 17 Dec 2026 00:46:02 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7df2c35e8fd4711c3ceedaa852526028f138c15124ead86aa08f779de4c1cd7`  
		Last Modified: Thu, 17 Dec 2026 00:46:02 GMT  
		Size: 662.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9985ff93296015c406649c1d5c6133ff0e1c66ead32afe71fafd6f8ffb726fd6`  
		Last Modified: Thu, 17 Dec 2026 00:46:03 GMT  
		Size: 1.4 KB (1448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66b32bad455b3dee030a4469574460920251be0991e54c78eeaf4f16e529dab3`  
		Last Modified: Thu, 17 Dec 2026 00:46:03 GMT  
		Size: 384.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cfc2979c6d71a77fef65726723fc14157fa0412b7a50c0477ec3879f1cd85db`  
		Last Modified: Thu, 17 Dec 2026 00:46:32 GMT  
		Size: 1.0 GB (1011394040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `silverpeas:latest` - unknown; unknown

```console
$ docker pull silverpeas@sha256:cd9cd2303fe907fe10ef12bbdce511597b9e9b07e6a6f2e456a0e095d1f8be85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.5 MB (18480790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87005a2af1727dc8016cbbd85dac2a0a2f7c76f6e6f84de06a6d74602e36486d`

```dockerfile
```

-	Layers:
	-	`sha256:f683a797a4a98c7748c7ec5785857a3f68ec75b525159ca10efb9413e579cfc0`  
		Last Modified: Thu, 17 Dec 2026 00:46:00 GMT  
		Size: 18.4 MB (18437985 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c12c7558db0f42683ce301dd0e0a1a2544ac3091b075939ada9ff3eadb321aa`  
		Last Modified: Thu, 17 Dec 2026 00:45:59 GMT  
		Size: 42.8 KB (42805 bytes)  
		MIME: application/vnd.in-toto+json
