## `clojure:temurin-11-tools-deps-1.12.8.1686-alpine`

```console
$ docker pull clojure@sha256:4a08b5b70a31524c863d4a53b1eb3f77ae7b1c0c9c1836d2df2b154f8a7e1d9a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1686-alpine` - linux; amd64

```console
$ docker pull clojure@sha256:79f10b33a6285070b306d7aaffe171c69dd0cca0cdb93fc3c5d6159f0dad0bff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **189.9 MB (189909510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f365eb74710a8bb0026faabb5e7a0656fabbc032b0ff06c7bbb5c2a2c7cd94ba`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["clj"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:45:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:45:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:45:04 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:45:04 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:45:04 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 19:45:15 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='9c178fe99090ae4fe67f2af3642f053757b54008ad1d538d8e871156050145d7';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_alpine-linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 30 Nov 2026 19:45:16 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:45:16 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:45:16 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 19:45:16 GMT
CMD ["jshell"]
# Mon, 07 Dec 2026 21:28:46 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:46 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:28:50 GMT
RUN apk add --no-cache curl bash make git rlwrap && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apk del curl # buildkit
# Mon, 07 Dec 2026 21:28:50 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:28:50 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45010f5f00279db3ca6f85b17f513eaeb854afbcc8fe15402c48d1bfecd9a4e9`  
		Last Modified: Mon, 30 Nov 2026 19:45:29 GMT  
		Size: 19.4 MB (19425847 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4292a1f54ed354de14049f13fbbd434f0c4159b940508dec78f06d41d3576439`  
		Last Modified: Mon, 30 Nov 2026 19:45:33 GMT  
		Size: 141.1 MB (141127213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10cba8db909427039fa3ca87e6a76fb97e8a657efed08d7e8be087cac432fce6`  
		Last Modified: Mon, 30 Nov 2026 19:45:29 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2307b2f4a9b53b5fda3eff5d4eef06ef1a52ded6fa758fd4aac71d0af67c5b67`  
		Last Modified: Mon, 30 Nov 2026 19:45:28 GMT  
		Size: 2.5 KB (2461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0965eb9aa105e871e8b6c468aae314f1b7300e43ee7bc0bd15bc28e7ac84b86`  
		Last Modified: Mon, 07 Dec 2026 21:29:00 GMT  
		Size: 25.5 MB (25499537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ed5acc8b2ca674911033393951048d0786641dfda3442d1c2fe02b941bd994`  
		Last Modified: Mon, 07 Dec 2026 21:28:59 GMT  
		Size: 618.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-alpine` - unknown; unknown

```console
$ docker pull clojure@sha256:750d7bc9e3946a82bb7eb1797d87a20971b480244e836ac010f7b128db1718db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1203780 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07a89b0250bf7eb1bf6fadcd73b3a8423e3a4427dd0203b55a5137f6f573d339`

```dockerfile
```

-	Layers:
	-	`sha256:7201b1694f3362bf11d045830c8109302f02592ea1dd0cecc02e4d92b15e63db`  
		Last Modified: Mon, 07 Dec 2026 21:28:59 GMT  
		Size: 1.2 MB (1190383 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25239ac1481e96d6790d74021088db8fc240db9e9ec4991330cb23461ead6bd8`  
		Last Modified: Mon, 07 Dec 2026 21:28:59 GMT  
		Size: 13.4 KB (13397 bytes)  
		MIME: application/vnd.in-toto+json
