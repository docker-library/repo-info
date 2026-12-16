## `jruby:9-jdk8`

```console
$ docker pull jruby@sha256:b8abbf9d3da9973bbbd966d4c9d1d8a96c68446acaa52191129ef45e2e7cb0f8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jruby:9-jdk8` - linux; amd64

```console
$ docker pull jruby@sha256:59c03badabf37d0bee3ff7e9a2ed5ce254262108f7acc79e023a5ad502718e45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **139.7 MB (139740541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1226c2ed7711570ce342cdcc0c1328b2c3f98c556af399caa6de8da46243f0ca`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["irb"]`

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
# Mon, 30 Nov 2026 19:43:16 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:43:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:43:16 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:43:16 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:43:16 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:43:20 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Mon, 30 Nov 2026 19:43:20 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:43:20 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:43:20 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Thu, 03 Dec 2026 22:56:48 GMT
RUN apt-get update && apt-get install -y libc6-dev make --no-install-recommends && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 22:56:49 GMT
ENV JRUBY_VERSION=9.4.16.1
# Thu, 03 Dec 2026 22:56:49 GMT
ENV JRUBY_SHA256=457c098b845134e17e63427494a077458523f50c4fc092f57f19fc661e1bc540
# Thu, 03 Dec 2026 22:56:49 GMT
RUN mkdir /opt/jruby   && curl -fSL https://repo1.maven.org/maven2/org/jruby/jruby-dist/${JRUBY_VERSION}/jruby-dist-${JRUBY_VERSION}-bin.tar.gz -o /tmp/jruby.tar.gz   && echo "$JRUBY_SHA256 /tmp/jruby.tar.gz" | sha256sum -c -   && tar -zx --strip-components=1 -f /tmp/jruby.tar.gz -C /opt/jruby   && rm /tmp/jruby.tar.gz   && update-alternatives --install /usr/local/bin/ruby ruby /opt/jruby/bin/jruby 1 # buildkit
# Thu, 03 Dec 2026 22:56:49 GMT
ENV PATH=/opt/jruby/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 03 Dec 2026 22:56:49 GMT
RUN mkdir -p /opt/jruby/etc 	&& { 		echo 'install: --no-document'; 		echo 'update: --no-document'; 	} >> /opt/jruby/etc/gemrc # buildkit
# Thu, 03 Dec 2026 22:56:55 GMT
RUN gem install bundler rake net-telnet xmlrpc # buildkit
# Thu, 03 Dec 2026 22:56:55 GMT
ENV GEM_HOME=/usr/local/bundle
# Thu, 03 Dec 2026 22:56:55 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Thu, 03 Dec 2026 22:56:55 GMT
ENV PATH=/usr/local/bundle/bin:/opt/jruby/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 03 Dec 2026 22:56:55 GMT
RUN mkdir -p "$GEM_HOME" && chmod 777 "$GEM_HOME" # buildkit
# Thu, 03 Dec 2026 22:56:55 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3e5a04f24beba3902aa1e50164fcda985a20a2b6bb3d0ba25035462ef9c84a1`  
		Last Modified: Mon, 30 Nov 2026 19:43:33 GMT  
		Size: 16.1 MB (16128396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f30a2c01342e253eb65db7452f860ec6fb948978b7e0e10b41b21799067a457`  
		Last Modified: Mon, 30 Nov 2026 19:43:34 GMT  
		Size: 55.2 MB (55212602 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5509565e12498913e59cca6770087b4099f9ec924ac714178d07144658ab28d`  
		Last Modified: Mon, 30 Nov 2026 19:43:32 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31a2735a40a8be1418bb9e4e3e16611e63c96a9e0b42ab1e9f04bd067ed9db5e`  
		Last Modified: Mon, 30 Nov 2026 19:43:32 GMT  
		Size: 2.5 KB (2484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a6b52354ed6610df97f95166725a983f2a7f3851f55a903897e5cb5ac97115a`  
		Last Modified: Thu, 03 Dec 2026 22:57:06 GMT  
		Size: 5.7 MB (5690652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca89af710aa8dad6a0e6137386f7bbc70411623dd5aa44841b158106dcf7ea23`  
		Last Modified: Thu, 03 Dec 2026 22:57:07 GMT  
		Size: 31.3 MB (31339066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2eb070d36a5ba9f0caec3ddd65be48de546387278189f6ab94915982273d84ae`  
		Last Modified: Thu, 03 Dec 2026 22:57:05 GMT  
		Size: 197.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30669cfc5b0a81ff7c6a8159c14c74ae6a35ea59b19a189be80428c4e65a25b7`  
		Last Modified: Thu, 03 Dec 2026 22:57:06 GMT  
		Size: 1.3 MB (1297059 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:877a6ced6b19d581cd0638db3e5ecfcd7a2b6a21d29b543b175b60ccc45ec86f`  
		Last Modified: Thu, 03 Dec 2026 22:57:07 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jruby:9-jdk8` - unknown; unknown

```console
$ docker pull jruby@sha256:12c711cbe79d29a285f19baf1b0b55d3e4cfb8dfced4743610ff273bc1ece2f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5502090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3ea5769050b235e911e7be108b1c72b0a1453a7f69b72a9db97e84a1ebaa5e7`

```dockerfile
```

-	Layers:
	-	`sha256:b68fc3a992cc210f9f08bbeaa3145699586b088bbe04c601d01ba1a575558cdf`  
		Last Modified: Thu, 03 Dec 2026 22:57:06 GMT  
		Size: 5.5 MB (5481846 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f61c5913f42e08229c95b93ffffb4b0a94c3306b93924b667723da9e5422f2d3`  
		Last Modified: Thu, 03 Dec 2026 22:57:06 GMT  
		Size: 20.2 KB (20244 bytes)  
		MIME: application/vnd.in-toto+json

### `jruby:9-jdk8` - linux; arm64 variant v8

```console
$ docker pull jruby@sha256:5083bdfa466178339f8671452384378087499714f4853735dc16cd7973d860a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.4 MB (135358625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ef7c1953d3306d4dc5511e3d3405a1c139513f0132c86f13bb20940f88a3e95`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["irb"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:33:03 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:33:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:33:03 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:33:03 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:33:03 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 02:33:08 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 02:33:09 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:33:09 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:33:09 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:03:15 GMT
RUN apt-get update && apt-get install -y libc6-dev make --no-install-recommends && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:03:16 GMT
ENV JRUBY_VERSION=9.4.16.1
# Wed, 16 Dec 2026 04:03:16 GMT
ENV JRUBY_SHA256=457c098b845134e17e63427494a077458523f50c4fc092f57f19fc661e1bc540
# Wed, 16 Dec 2026 04:03:16 GMT
RUN mkdir /opt/jruby   && curl -fSL https://repo1.maven.org/maven2/org/jruby/jruby-dist/${JRUBY_VERSION}/jruby-dist-${JRUBY_VERSION}-bin.tar.gz -o /tmp/jruby.tar.gz   && echo "$JRUBY_SHA256 /tmp/jruby.tar.gz" | sha256sum -c -   && tar -zx --strip-components=1 -f /tmp/jruby.tar.gz -C /opt/jruby   && rm /tmp/jruby.tar.gz   && update-alternatives --install /usr/local/bin/ruby ruby /opt/jruby/bin/jruby 1 # buildkit
# Wed, 16 Dec 2026 04:03:16 GMT
ENV PATH=/opt/jruby/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:03:16 GMT
RUN mkdir -p /opt/jruby/etc 	&& { 		echo 'install: --no-document'; 		echo 'update: --no-document'; 	} >> /opt/jruby/etc/gemrc # buildkit
# Wed, 16 Dec 2026 04:03:23 GMT
RUN gem install bundler rake net-telnet xmlrpc # buildkit
# Wed, 16 Dec 2026 04:03:23 GMT
ENV GEM_HOME=/usr/local/bundle
# Wed, 16 Dec 2026 04:03:23 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Wed, 16 Dec 2026 04:03:23 GMT
ENV PATH=/usr/local/bundle/bin:/opt/jruby/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:03:23 GMT
RUN mkdir -p "$GEM_HOME" && chmod 777 "$GEM_HOME" # buildkit
# Wed, 16 Dec 2026 04:03:23 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf30c732b2b46bd34343fd3685cfae286a041dd41b96067efd96a6ad7b974898`  
		Last Modified: Wed, 16 Dec 2026 02:33:54 GMT  
		Size: 16.1 MB (16050712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:759da1f2eda35f303c5fa1e1122a7a61472d3610b60a7eb7860d6667fb198a2f`  
		Last Modified: Wed, 16 Dec 2026 02:33:55 GMT  
		Size: 54.3 MB (54309434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:471636939bf9d68bb05f3e775aca2d4b9031ca753b5b3b92a1c27ee1ce9c96bb`  
		Last Modified: Wed, 16 Dec 2026 02:33:53 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30b00eada3f5e6159327c8122a62045322db05583b4ff91160bea03499bdd0bb`  
		Last Modified: Wed, 16 Dec 2026 02:33:53 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5979a89d9cc0bd06a5824b76652e0ffbe3931b42d5ae20e08ccca64467958d8f`  
		Last Modified: Wed, 16 Dec 2026 04:04:12 GMT  
		Size: 4.5 MB (4548577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5958b3c84edcca1e081a92324404b4cba3665055870850d057d0070b6a8f1d6c`  
		Last Modified: Wed, 16 Dec 2026 04:04:13 GMT  
		Size: 31.3 MB (31339218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3131885ade3855986254150659e2adc693d186e75252c60115946543cf24650`  
		Last Modified: Wed, 16 Dec 2026 04:04:12 GMT  
		Size: 197.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dde887f69b62357b5dc9576684008be82aa48f50004c4b4172919721832281de`  
		Last Modified: Wed, 16 Dec 2026 04:04:12 GMT  
		Size: 1.3 MB (1297366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a6b6ab41a09e9d9c414f5ab280e768d5c3b86deb482a2085b120082b6080cc`  
		Last Modified: Wed, 16 Dec 2026 04:04:13 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jruby:9-jdk8` - unknown; unknown

```console
$ docker pull jruby@sha256:e1c1784c15b2142d643db1661504fff2c3caa05dfc1054062b8938261a1d97cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5529380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67905a8866c607e859a3978edfa0f1d9948b7f9430226369c1e8909b59520b22`

```dockerfile
```

-	Layers:
	-	`sha256:6b85704b547ab3412d682aacc953cf4965900ab933b6c81c496306fc9aa703a2`  
		Last Modified: Wed, 16 Dec 2026 04:04:12 GMT  
		Size: 5.5 MB (5508925 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ceffb64ccc76f4a3bc746a8147605d2c8af4e1b25cfe2de5082552dc188a98a`  
		Last Modified: Wed, 16 Dec 2026 04:04:12 GMT  
		Size: 20.5 KB (20455 bytes)  
		MIME: application/vnd.in-toto+json
