## `flink:scala_2.12-java21`

```console
$ docker pull flink@sha256:f62753478f32e469e09e9347485ebfc0cb6e07d12f7894e5f19d423d6ddb61cc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `flink:scala_2.12-java21` - linux; amd64

```console
$ docker pull flink@sha256:7a1355b648974dc069b5937378eed3c064cc175a38fc87811bcf577ba06f15cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **706.3 MB (706251538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85a1d1d036d725a3113f7735f344706324b806356ecf2c3cf880626a6fd83aef`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["help"]`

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
# Wed, 02 Dec 2026 05:09:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:09:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:09:36 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:09:36 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:09:36 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 02 Dec 2026 05:10:03 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        riscv64)          ESUM='bc5acf3fb17a177e808cddad7c0b33613425fc0e5bf737212ab5de2a09283a80';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_riscv64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:10:03 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:10:03 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:10:03 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 07 Dec 2026 19:11:15 GMT
RUN set -ex;   apt-get update;   apt-get -y install gpg libsnappy1v5 gettext-base libjemalloc-dev;   rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 07 Dec 2026 19:11:15 GMT
ENV FLINK_TGZ_URL=https://dlcdn.apache.org/flink/flink-2.3.1/flink-2.3.1-bin-scala_2.12.tgz FLINK_ASC_URL=https://downloads.apache.org/flink/flink-2.3.1/flink-2.3.1-bin-scala_2.12.tgz.asc GPG_KEY=DD8E6D700C7B5D22CEF711C557DD44DE3590F304 CHECK_GPG=true
# Mon, 07 Dec 2026 19:11:15 GMT
ENV FLINK_HOME=/opt/flink
# Mon, 07 Dec 2026 19:11:15 GMT
ENV PATH=/opt/flink/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 19:11:15 GMT
RUN groupadd --system --gid=9999 flink &&     useradd --system --home-dir $FLINK_HOME --uid=9999 --gid=flink flink # buildkit
# Mon, 07 Dec 2026 19:11:15 GMT
WORKDIR /opt/flink
# Mon, 07 Dec 2026 19:11:40 GMT
RUN set -ex;   wget -nv -O flink.tgz "$FLINK_TGZ_URL";     if [ "$CHECK_GPG" = "true" ]; then     wget -nv -O flink.tgz.asc "$FLINK_ASC_URL";     export GNUPGHOME="$(mktemp -d)";     for server in hkps://keys.openpgp.org $(shuf -e                             keyserver.ubuntu.com                             hkp://keyserver.ubuntu.com:80                             pgp.mit.edu) ; do         gpg --batch --keyserver "$server" --recv-keys "$GPG_KEY" && break || : ;     done &&     gpg --batch --verify flink.tgz.asc flink.tgz;     gpgconf --kill all;     rm -rf "$GNUPGHOME" flink.tgz.asc;   fi;     tar -xf flink.tgz --strip-components=1;   rm flink.tgz;     chown -R flink:flink .;     CONF_FILE="${FLINK_HOME}/conf/config.yaml";   /bin/bash "$FLINK_HOME/bin/config-parser-utils.sh" "${FLINK_HOME}/conf" "${FLINK_HOME}/bin" "${FLINK_HOME}/lib"     "-repKV" "rest.address,localhost,0.0.0.0"     "-repKV" "rest.bind-address,localhost,0.0.0.0"     "-repKV" "jobmanager.bind-host,localhost,0.0.0.0"     "-repKV" "taskmanager.bind-host,localhost,0.0.0.0"     "-rmKV" "taskmanager.host=localhost"; # buildkit
# Mon, 07 Dec 2026 19:11:40 GMT
USER flink
# Mon, 07 Dec 2026 19:11:40 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:11:40 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 07 Dec 2026 19:11:40 GMT
EXPOSE map[6123/tcp:{} 8081/tcp:{}]
# Mon, 07 Dec 2026 19:11:40 GMT
CMD ["help"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd11aa3c52b23f6514c427e16180469197c9903b3a17c9ee41ab25d4d4c059a7`  
		Last Modified: Wed, 02 Dec 2026 05:09:52 GMT  
		Size: 19.4 MB (19365160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64b9ace4e8785dabc14fab346b69b5b05f99b19bf88126fbebaf0739b8cbbc05`  
		Last Modified: Wed, 02 Dec 2026 05:10:16 GMT  
		Size: 53.2 MB (53227070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a7fa870f9f963d3f56366b8cf890588711ccc8c08d733c7f064486bc8e54df2`  
		Last Modified: Wed, 02 Dec 2026 05:10:14 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:153a09ab615a856062bf47f6c55adc665221c4d3aed8756ba0b4cdcc2f75d08e`  
		Last Modified: Wed, 02 Dec 2026 05:10:14 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:955e15f3adbe6a0ea85ef91625dd1adfe24c6812878aac2d91c1bda5d15c83ee`  
		Last Modified: Mon, 07 Dec 2026 19:12:11 GMT  
		Size: 1.3 MB (1323734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1233ad9633fde30f66b9a8d9116e0fd1b07aceebc153eed0c4a101e5ee9bf2b4`  
		Last Modified: Mon, 07 Dec 2026 19:12:11 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2814ca69b4ca76d8b3efa47e7b6403275a1b0cfbc214f0ad1692ce432dfa3114`  
		Last Modified: Mon, 07 Dec 2026 19:12:11 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8a716a81086d8d7e6c2f2732b734bd4ae9b61913ed02b399721a6aba8d8a3ae`  
		Last Modified: Mon, 07 Dec 2026 19:12:23 GMT  
		Size: 602.5 MB (602535621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68150d487997c5948802e9c5fb286b595f8ca76afa889d5f4afa35857046c772`  
		Last Modified: Mon, 07 Dec 2026 19:12:13 GMT  
		Size: 2.2 KB (2237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `flink:scala_2.12-java21` - unknown; unknown

```console
$ docker pull flink@sha256:6f6d90472df0ebe25a50f28ef46691647d25d185418dfdf12afa0f3921db3903
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3399032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5699c5b9ddc680f5cc1998d9e8e2074b9a3d935bbc1f5cca229012ea1663ad84`

```dockerfile
```

-	Layers:
	-	`sha256:a1b22f9fef5445e860b5672710375ac5208ab4ec09ca5f669818dbc52c646ced`  
		Last Modified: Mon, 07 Dec 2026 19:12:11 GMT  
		Size: 3.4 MB (3375257 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb5b90020c586047dee62517e98bc31842289147d676194f509a06ca34a72f53`  
		Last Modified: Mon, 07 Dec 2026 19:12:11 GMT  
		Size: 23.8 KB (23775 bytes)  
		MIME: application/vnd.in-toto+json

### `flink:scala_2.12-java21` - linux; arm64 variant v8

```console
$ docker pull flink@sha256:d5969216e1ea02b0d602077758c17805f52d110bf5c6e8bfc1ce22d74701412a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **704.3 MB (704348069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c030393f0f5cc9be73baa3785bf62a14b4b78b279730897ed86addb8a2fae96a`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["help"]`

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
# Wed, 02 Dec 2026 05:10:00 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:10:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:10:00 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:10:00 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:10:00 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 02 Dec 2026 05:10:05 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        riscv64)          ESUM='bc5acf3fb17a177e808cddad7c0b33613425fc0e5bf737212ab5de2a09283a80';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_riscv64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:10:06 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:10:06 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:10:06 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 07 Dec 2026 19:11:03 GMT
RUN set -ex;   apt-get update;   apt-get -y install gpg libsnappy1v5 gettext-base libjemalloc-dev;   rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 07 Dec 2026 19:11:03 GMT
ENV FLINK_TGZ_URL=https://dlcdn.apache.org/flink/flink-2.3.1/flink-2.3.1-bin-scala_2.12.tgz FLINK_ASC_URL=https://downloads.apache.org/flink/flink-2.3.1/flink-2.3.1-bin-scala_2.12.tgz.asc GPG_KEY=DD8E6D700C7B5D22CEF711C557DD44DE3590F304 CHECK_GPG=true
# Mon, 07 Dec 2026 19:11:03 GMT
ENV FLINK_HOME=/opt/flink
# Mon, 07 Dec 2026 19:11:03 GMT
ENV PATH=/opt/flink/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 19:11:03 GMT
RUN groupadd --system --gid=9999 flink &&     useradd --system --home-dir $FLINK_HOME --uid=9999 --gid=flink flink # buildkit
# Mon, 07 Dec 2026 19:11:03 GMT
WORKDIR /opt/flink
# Mon, 07 Dec 2026 19:11:39 GMT
RUN set -ex;   wget -nv -O flink.tgz "$FLINK_TGZ_URL";     if [ "$CHECK_GPG" = "true" ]; then     wget -nv -O flink.tgz.asc "$FLINK_ASC_URL";     export GNUPGHOME="$(mktemp -d)";     for server in hkps://keys.openpgp.org $(shuf -e                             keyserver.ubuntu.com                             hkp://keyserver.ubuntu.com:80                             pgp.mit.edu) ; do         gpg --batch --keyserver "$server" --recv-keys "$GPG_KEY" && break || : ;     done &&     gpg --batch --verify flink.tgz.asc flink.tgz;     gpgconf --kill all;     rm -rf "$GNUPGHOME" flink.tgz.asc;   fi;     tar -xf flink.tgz --strip-components=1;   rm flink.tgz;     chown -R flink:flink .;     CONF_FILE="${FLINK_HOME}/conf/config.yaml";   /bin/bash "$FLINK_HOME/bin/config-parser-utils.sh" "${FLINK_HOME}/conf" "${FLINK_HOME}/bin" "${FLINK_HOME}/lib"     "-repKV" "rest.address,localhost,0.0.0.0"     "-repKV" "rest.bind-address,localhost,0.0.0.0"     "-repKV" "jobmanager.bind-host,localhost,0.0.0.0"     "-repKV" "taskmanager.bind-host,localhost,0.0.0.0"     "-rmKV" "taskmanager.host=localhost"; # buildkit
# Mon, 07 Dec 2026 19:11:39 GMT
USER flink
# Mon, 07 Dec 2026 19:11:39 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:11:39 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 07 Dec 2026 19:11:39 GMT
EXPOSE map[6123/tcp:{} 8081/tcp:{}]
# Mon, 07 Dec 2026 19:11:39 GMT
CMD ["help"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5ace39bb1d59043c8fb90d58e9d68b23a9ad320764f163090bfec49e208dd51`  
		Last Modified: Wed, 02 Dec 2026 05:10:19 GMT  
		Size: 19.2 MB (19241215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be8bb2cda4e8172635a19b459417044ab159ec6ca45292393429ae5342592633`  
		Last Modified: Wed, 02 Dec 2026 05:10:20 GMT  
		Size: 52.4 MB (52412328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b9d75e61d825398267141aab20445425eeedbc776ef7e40bfc279363e62ad82`  
		Last Modified: Wed, 02 Dec 2026 05:10:18 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd115c954c7cea8689d9d4269ef004acd656e8995f300dc2c079f91293c317d6`  
		Last Modified: Wed, 02 Dec 2026 05:10:18 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:768d7e28e39eff5987da03cd73e7b7a1d170ab23dc2759955d9030ef3fb8498b`  
		Last Modified: Mon, 07 Dec 2026 19:12:14 GMT  
		Size: 1.2 MB (1188430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11bbe87ed02738123d83ac3c0928cc7a88b925ce54b3ea0c64f2a85592db242e`  
		Last Modified: Mon, 07 Dec 2026 19:12:14 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6704c2e8ef6c78993e7124aa0cae74f024d71620e08d382fa247654c16ffba64`  
		Last Modified: Mon, 07 Dec 2026 19:12:14 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87f2f89862b50127aca0791c030bbdb3e97564196ea65fa3f42655d1f44f57fb`  
		Last Modified: Mon, 07 Dec 2026 19:12:24 GMT  
		Size: 602.5 MB (602535588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9ecba4e93dbb1636bae49cf0dc37863161372a8fb1b635ef4ae794103b3f6a6`  
		Last Modified: Mon, 07 Dec 2026 19:12:15 GMT  
		Size: 2.2 KB (2234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `flink:scala_2.12-java21` - unknown; unknown

```console
$ docker pull flink@sha256:c1c2e8f4b95acb2293fefbee98c4cd4a34f145e4bf7367c20bf662dee103da90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3399690 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f175cad7a2677023a0b919e44f36b4766f8ed1c9588ad0732c4cb3672cd2da8d`

```dockerfile
```

-	Layers:
	-	`sha256:d74b8a42b0ab34b293ab04efa196c94fb1a7dfad42ca382d0bfbcd7bbd55339b`  
		Last Modified: Mon, 07 Dec 2026 19:12:14 GMT  
		Size: 3.4 MB (3375757 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d924bc60d2bc86380d8b0e42c806b140c1f62ec07520c435fcfc51f5c9cd4ea4`  
		Last Modified: Mon, 07 Dec 2026 19:12:14 GMT  
		Size: 23.9 KB (23933 bytes)  
		MIME: application/vnd.in-toto+json
