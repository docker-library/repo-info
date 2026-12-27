## `clojure:temurin-8-tools-deps-1.12.8.1691-noble`

```console
$ docker pull clojure@sha256:3d45da9c0ca6f5a5b4b48edf5546eb59580ddcb96ffd4433aa983e68020711b1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1691-noble` - linux; amd64

```console
$ docker pull clojure@sha256:c459dd5a550fd7a62c9a2e5a5e576e154873c48cd9929dad39c8045053cb8a9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.7 MB (157711040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a7dd6d9a4a440b5b96e6c269986d38972eb14db15810fafabf277e9e91ff56`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:31:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:31:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:31:57 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:31:57 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:31:57 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 02:32:00 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 02:32:01 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:32:01 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:32:01 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Sat, 26 Dec 2026 23:09:08 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:09:08 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:09:22 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" # buildkit
# Sat, 26 Dec 2026 23:09:22 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:09:22 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d609bc098dc5e695aafff80e272ed154205c0cd1dcff6232b689e739d4fb599`  
		Last Modified: Wed, 16 Dec 2026 02:32:44 GMT  
		Size: 17.0 MB (16963408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da305d4be44e7b7d9f23c9cd8455525cbdbee0d60c7f83a81bec41fc31f3d82e`  
		Last Modified: Wed, 16 Dec 2026 02:32:45 GMT  
		Size: 55.2 MB (55212661 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f813dbf6c2a10ead00dc5d14c2ddf5665e14427f7a55970a89271d7c6ddf16c`  
		Last Modified: Wed, 16 Dec 2026 02:32:43 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1077dd04ede13cc0acab2abd360378b5852271a1b37f438385adac001ff1e9b3`  
		Last Modified: Wed, 16 Dec 2026 02:32:43 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0179a905c111e2307b81032d53c949b95d4273a565a9b0a2c0730287b19f813`  
		Last Modified: Sat, 26 Dec 2026 23:10:02 GMT  
		Size: 55.7 MB (55735891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1481d92e0c621752c5662c087a821efc217bd69f0748e78d177ce84043d58541`  
		Last Modified: Sat, 26 Dec 2026 23:10:00 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-noble` - unknown; unknown

```console
$ docker pull clojure@sha256:36a08f71ff2aaf316ffdc23efb7a44bd1f3030fc5e5dc8a811a871f17d114bc1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5933950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f46deb67768059091476e87b0ce3639851e626742555d1d53ae728f13e0b1469`

```dockerfile
```

-	Layers:
	-	`sha256:49726a8fbec5c1254bf967e4464b1b6025eaad3622452ef48565a2da12e45069`  
		Last Modified: Sat, 26 Dec 2026 23:10:00 GMT  
		Size: 5.9 MB (5919778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:79e35ec118bb5206b4674a9d20d50c2a3e61c3cbe2d57d0ecad9db9bfe79f827`  
		Last Modified: Sat, 26 Dec 2026 23:10:00 GMT  
		Size: 14.2 KB (14172 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1691-noble` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:63266cf73b765516158f5f9d70984d0cc620f8f799e89820ef923e06534651ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **155.9 MB (155883295 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353efa669fa6be20f66b1d6bb4cf41801ff1ee54f8a70fd8a9d7a31e1e4d96d1`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:32:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:32:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:32:48 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:32:48 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:32:48 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 02:32:52 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 02:32:52 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:32:52 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:32:52 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Sat, 26 Dec 2026 23:15:25 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:15:25 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:16:02 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" # buildkit
# Sat, 26 Dec 2026 23:16:02 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:16:02 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9af9321567ea673a2720259338efe0a7424ff3aaa1f9b118c4ea1ab625261c65`  
		Last Modified: Wed, 16 Dec 2026 02:33:35 GMT  
		Size: 17.0 MB (16978444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad5aa0ec799522dcfa17950654543d339934be615af97be513882032dfbf9b65`  
		Last Modified: Wed, 16 Dec 2026 02:33:36 GMT  
		Size: 54.3 MB (54309398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58778d2d7a281dd45b9a4a6520d2983b512c3fd3245bbc528082da8bc1c7b9b1`  
		Last Modified: Wed, 16 Dec 2026 02:33:34 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b4448c9c5e599d2b361ea88b0fab92f24a715ce314c321e24b4ad624c5c0b25`  
		Last Modified: Wed, 16 Dec 2026 02:33:34 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c77451d202938e22da47fbd8b208d641c817e102431735d4c759fbfcf54c9c05`  
		Last Modified: Sat, 26 Dec 2026 23:16:47 GMT  
		Size: 55.6 MB (55624479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e42dee54a3f9eb194d2bb7d280ef881dc40b77ecd4ecd356800b3e54d1953e16`  
		Last Modified: Sat, 26 Dec 2026 23:16:46 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-noble` - unknown; unknown

```console
$ docker pull clojure@sha256:e142e0bdd0f3520efe818464f2791743df385ba2307058625f5aedfd221ba710
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5941354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1574f6400c769b5bb56151a72e21bf53966aca99dcab4e31e56860327891cd3c`

```dockerfile
```

-	Layers:
	-	`sha256:a24f95d02943c4683c41115089bc8dad1e776e804df26c2fc8a19cb6c5d52e96`  
		Last Modified: Sat, 26 Dec 2026 23:16:46 GMT  
		Size: 5.9 MB (5927066 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:04b8d3ee524697204f0c93534ed2adb4ff87e1168d6b38f96c95d71130a16c4d`  
		Last Modified: Sat, 26 Dec 2026 23:16:45 GMT  
		Size: 14.3 KB (14288 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1691-noble` - linux; ppc64le

```console
$ docker pull clojure@sha256:6c9ab826a51678063f168f45edadd9ebbbdd07bd97af8e224d34613a83036259
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.5 MB (166530242 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66746f113ac9158d983533f39b88e73af75653ba0986c024b80b1e1e609f8507`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:59:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 03:59:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 03:59:55 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 03:59:55 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:59:55 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 04:00:02 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 04:00:03 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:00:03 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:00:03 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Sat, 26 Dec 2026 23:43:56 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:43:56 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:44:37 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" # buildkit
# Sat, 26 Dec 2026 23:44:38 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:44:38 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cd0f5889bcdcb6fdd36d7ab305073b915404b4838aff9bd7c474e0dd3165b60`  
		Last Modified: Wed, 16 Dec 2026 04:01:24 GMT  
		Size: 18.8 MB (18775370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:190cbfc0ab97ebee78c6f1239bec8035cd71c78807610d58f2bbf9f37bccefb7`  
		Last Modified: Wed, 16 Dec 2026 04:01:25 GMT  
		Size: 52.7 MB (52712947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3428dfa17424302ca05cd5e31cf454375e76ce7658d49093a11d241e3cda71d4`  
		Last Modified: Wed, 16 Dec 2026 04:01:23 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19f0ddb96e5329a3a63b647e22827b9a88d31edae94adf7ba314bb0d58a1d0d7`  
		Last Modified: Wed, 16 Dec 2026 04:01:23 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb3a14bc4ef6aba1a7ff144b394d5af1b5ce8cde9b02ba324bdf5b9ab42b6aaa`  
		Last Modified: Sat, 26 Dec 2026 23:46:04 GMT  
		Size: 60.6 MB (60627896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8893a89da3aafbbf322e9284e28a9864089fc1be55394b625920ee5613a197e2`  
		Last Modified: Sat, 26 Dec 2026 23:46:02 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-noble` - unknown; unknown

```console
$ docker pull clojure@sha256:222afeaea3f99034a82a1ed028c23e6d12be7b7dde70788a356368fcbf179fcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5939426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78665b2e6aed4bc716e5f0466491ffe5061b3f19dc08090c577a383f24969642`

```dockerfile
```

-	Layers:
	-	`sha256:5b677863bfd0b9eb615660e7f1dd8007523b340a6aaff28bd695d2849b1de885`  
		Last Modified: Sat, 26 Dec 2026 23:46:02 GMT  
		Size: 5.9 MB (5925204 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6bd00018d93f58d4c8520ab423a09a8038776f5a4cda66cfc1166b0cbd678550`  
		Last Modified: Sat, 26 Dec 2026 23:46:02 GMT  
		Size: 14.2 KB (14222 bytes)  
		MIME: application/vnd.in-toto+json
