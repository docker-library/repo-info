## `jruby:9-jdk8`

```console
$ docker pull jruby@sha256:f4c0468ba602d0d4d89fd52dcfae92a2eee78d01b1b88fd2303478fafb392ea9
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
$ docker pull jruby@sha256:3e9dbab7ecf5646074ba24bbdc6f4de475b6ba649cf03bb6274c9fa1c9003006
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.6 MB (135571234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f318ca27c93af0312ee890f40d256841c985c2e13369d2482d2410fcab209b4`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["irb"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:41:40 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:41:40 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:41:40 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:41:40 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:41:40 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:41:44 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Mon, 30 Nov 2026 19:41:44 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:41:44 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:41:44 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Thu, 03 Dec 2026 22:56:50 GMT
RUN apt-get update && apt-get install -y libc6-dev make --no-install-recommends && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 22:56:51 GMT
ENV JRUBY_VERSION=9.4.16.1
# Thu, 03 Dec 2026 22:56:51 GMT
ENV JRUBY_SHA256=457c098b845134e17e63427494a077458523f50c4fc092f57f19fc661e1bc540
# Thu, 03 Dec 2026 22:56:51 GMT
RUN mkdir /opt/jruby   && curl -fSL https://repo1.maven.org/maven2/org/jruby/jruby-dist/${JRUBY_VERSION}/jruby-dist-${JRUBY_VERSION}-bin.tar.gz -o /tmp/jruby.tar.gz   && echo "$JRUBY_SHA256 /tmp/jruby.tar.gz" | sha256sum -c -   && tar -zx --strip-components=1 -f /tmp/jruby.tar.gz -C /opt/jruby   && rm /tmp/jruby.tar.gz   && update-alternatives --install /usr/local/bin/ruby ruby /opt/jruby/bin/jruby 1 # buildkit
# Thu, 03 Dec 2026 22:56:51 GMT
ENV PATH=/opt/jruby/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 03 Dec 2026 22:56:51 GMT
RUN mkdir -p /opt/jruby/etc 	&& { 		echo 'install: --no-document'; 		echo 'update: --no-document'; 	} >> /opt/jruby/etc/gemrc # buildkit
# Thu, 03 Dec 2026 22:56:57 GMT
RUN gem install bundler rake net-telnet xmlrpc # buildkit
# Thu, 03 Dec 2026 22:56:57 GMT
ENV GEM_HOME=/usr/local/bundle
# Thu, 03 Dec 2026 22:56:57 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Thu, 03 Dec 2026 22:56:57 GMT
ENV PATH=/usr/local/bundle/bin:/opt/jruby/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 03 Dec 2026 22:56:57 GMT
RUN mkdir -p "$GEM_HOME" && chmod 777 "$GEM_HOME" # buildkit
# Thu, 03 Dec 2026 22:56:57 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a20b65248deabddff3928d1b26d893aa2e7a8afe2354a5910a6367014451b848`  
		Last Modified: Mon, 30 Nov 2026 19:41:57 GMT  
		Size: 16.1 MB (16063721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccaa60429ba2b5d7d1a0a910d57ef7a11e3e1a2fea01577cfc28413f45a7021e`  
		Last Modified: Mon, 30 Nov 2026 19:41:58 GMT  
		Size: 54.3 MB (54309391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a58590d462bf82e5bae13ef65df2e83d62f1f0bb6263684fc41ca934b922da9d`  
		Last Modified: Mon, 30 Nov 2026 19:41:57 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f3711778b68b32cf71704b845f7727916ba5dbe8ebedf413b5a651c33fabc33`  
		Last Modified: Mon, 30 Nov 2026 19:41:57 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2415ec6c3ad090976faace141c9526bc462c751740be1333bab9226bd583659`  
		Last Modified: Thu, 03 Dec 2026 22:57:08 GMT  
		Size: 4.6 MB (4557747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eda88f87a91f5491a7ab047af0d02a914a2459c2bc09a0478bec21dbf87a14bb`  
		Last Modified: Thu, 03 Dec 2026 22:57:09 GMT  
		Size: 31.3 MB (31338922 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed61208b0bffec5d08daf16fe6c548f8c4491013d3998d41c89e59b0b73a075d`  
		Last Modified: Thu, 03 Dec 2026 22:57:08 GMT  
		Size: 199.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef1c64d6bb692ce73bfc8709d2ba6b6e3da965655c868bed022c07826feb04ae`  
		Last Modified: Thu, 03 Dec 2026 22:57:08 GMT  
		Size: 1.3 MB (1297098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dd0f7e8133ce4019d33fe6e865318c624184eca7b0fe9bd5a68d19579e10a4e`  
		Last Modified: Thu, 03 Dec 2026 22:57:09 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jruby:9-jdk8` - unknown; unknown

```console
$ docker pull jruby@sha256:036d6f7106db2a2c1a8937eb9c0acb6a6d8dfe2e53ac4b675df7bb4e2ca7ad62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5474481 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b245d11681393a9a1d621d20b9cdb968c789dc0dd6fbb77e632205821f73316`

```dockerfile
```

-	Layers:
	-	`sha256:7e4a2f1abf4a94aa21c4a09b3479cdb01f0a714bd9dee6397929856b4fc1ef57`  
		Last Modified: Thu, 03 Dec 2026 22:57:08 GMT  
		Size: 5.5 MB (5454025 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:661d476c738733365901f18e8a4555a656d8b703e3928afd3caf33a0c89e92b1`  
		Last Modified: Thu, 03 Dec 2026 22:57:08 GMT  
		Size: 20.5 KB (20456 bytes)  
		MIME: application/vnd.in-toto+json
