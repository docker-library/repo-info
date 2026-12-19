## `clojure:temurin-25-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:fcf87078051a33140b7c0d7c96bc996fd9e42d1de1ae72efbab777f2ea1ad65e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:b6c64f88aeb1906efea471d2592545fb4113376f397a03e26adb4061eb139930
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.5 MB (165537224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0a0a26a4a8ec9486d4142c0149edbbe8f5372dfd7940fbdb9af87a133364c1f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:17:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:17:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:17:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:17:51 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:17:51 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:17:51 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:19:03 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:19:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:19:03 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:19:04 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:19:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:19:04 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:19:04 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9011e09ce1a19dadb967a23e45b5a8a7750a9312373726d575fe966368d060b5`  
		Last Modified: Sat, 19 Dec 2026 03:19:52 GMT  
		Size: 92.6 MB (92613939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8b79caf3a32e20d04d56345a2fa844a0538e754602931f9faa217fed64ab84e`  
		Last Modified: Sat, 19 Dec 2026 03:19:50 GMT  
		Size: 18.9 MB (18903156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06254eed8894d21b8944a77305fc52686411eddd34553e3f994f8c174ee35dda`  
		Last Modified: Sat, 19 Dec 2026 03:19:49 GMT  
		Size: 4.5 MB (4515210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39bb8c5d71a24035de54bc2a15623f1bd7b8eea3b8eeeb49f080f8c7a66ad894`  
		Last Modified: Sat, 19 Dec 2026 03:19:49 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:6b013ff3f04e19c4913121b8e17ddb971188025fba28e87d4570e04166786ecc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3844929 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e14e199bb584fe7b9ff4fa163fee9bab8ba06586d5875c7094fd476c90b9400c`

```dockerfile
```

-	Layers:
	-	`sha256:c0ea315b4bd921ed308fe5c150b48962d5b0e5d64612cd63ada4a0b0e11e64b7`  
		Last Modified: Sat, 19 Dec 2026 03:19:49 GMT  
		Size: 3.8 MB (3825988 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a9caafeee6b5e67ae7e2096a86be3c71aee702bdf731ca8096c42086aa60886`  
		Last Modified: Sat, 19 Dec 2026 03:19:49 GMT  
		Size: 18.9 KB (18941 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:64c69a87625b56376bb53ab2ec6e22508765c5b1dc6339ea4678f23e54e05433
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.8 MB (164800782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ca315eaab723fe6e31c922cf8b1fc38e138197afa5091887d91ded8337f5e7e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:26:32 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:26:32 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:26:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:26:32 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:26:32 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:26:32 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:27:48 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:27:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:27:48 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:27:50 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:27:50 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:27:50 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:27:50 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ed0fc24d4ca81beab8cbd218484608b868b5c6ad1cbc884fa8ab25c0d662cda`  
		Last Modified: Sat, 19 Dec 2026 03:28:45 GMT  
		Size: 91.6 MB (91553887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fcd35e2220d43dda7e965e12629300e1013e482835d29628f0666a2bf397b28`  
		Last Modified: Sat, 19 Dec 2026 03:28:44 GMT  
		Size: 18.9 MB (18862682 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:793e90152a28a93e006f5fb423b7ae5e48ef11fb8b49bc20b0c3918a8401c081`  
		Last Modified: Sat, 19 Dec 2026 03:28:43 GMT  
		Size: 4.5 MB (4515220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88c0f8a893466e0853c67a6a835c3922198c351496304943350a4db5a750b59f`  
		Last Modified: Sat, 19 Dec 2026 03:28:43 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:2ec8056d2e91dc78990e08b007d9ee14f1f8d8adda32f4644a4522c49386c655
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3845361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0721ecb144d41d66d1f6e70b13c4b26440e3934daf9e851dd21772edeab399a8`

```dockerfile
```

-	Layers:
	-	`sha256:46fae9d5c5a0c99bb43f68cadba5e371c72f3afa9def597b4ada389d43791c98`  
		Last Modified: Sat, 19 Dec 2026 03:28:43 GMT  
		Size: 3.8 MB (3826277 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db71fb79050b9a1c5de829da9e27db2538d22bee904a2d988e111b45966fe1ce`  
		Last Modified: Sat, 19 Dec 2026 03:28:43 GMT  
		Size: 19.1 KB (19084 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:58a4c42d9580e4828a006f5e4ce2105efc10f9f65fac42a9be43b51e5ad06d1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.9 MB (166907065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b44cdaf6ae0e797b2f66bd035308d861903b43aacabd0be7de562f1c96b21bf1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:46:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:46:05 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:46:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:46:05 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 10:46:05 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 10:46:06 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:49:19 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 10:49:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 10:49:19 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 10:49:22 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 10:49:23 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:49:23 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:49:23 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41861245e266c8f3b3e3c9de9c15ee15592af66d49f4fb6f037851e7dbd53a07`  
		Last Modified: Sat, 19 Dec 2026 10:50:34 GMT  
		Size: 90.1 MB (90119608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37b408258366a2c4a8c1747e82b6b195d638530f3ae95527e3ead3fbfd184d9b`  
		Last Modified: Sat, 19 Dec 2026 10:50:32 GMT  
		Size: 19.0 MB (18958312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91ff8fe108997f1d4fb9008a0f9d96c525696035034857c8affeb2d75dc12cd`  
		Last Modified: Sat, 19 Dec 2026 10:50:32 GMT  
		Size: 4.5 MB (4515217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2669a9e4c053657a2657bc6ecf464395769864d4c68297ab8fe9922f933fd27`  
		Last Modified: Sat, 19 Dec 2026 10:50:31 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:1c0b95871c92ab56a843b914a7dac234fbfce843aaaaf3b35075f3c1e75f47ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3827612 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67e471143136a059a4604062b48010d0c8fcf4610c2725d6801e4ff8a5f0a2dc`

```dockerfile
```

-	Layers:
	-	`sha256:87981c56bea29b3d6bb66c3cdb1b1f57834b4e332e349159da0c90fcc06f55e1`  
		Last Modified: Sat, 19 Dec 2026 10:50:32 GMT  
		Size: 3.8 MB (3808615 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c16b0d8fb68ac2cce2fadd7902ab2d3d6fa4288167e7e99c81353552480f1f96`  
		Last Modified: Sat, 19 Dec 2026 10:50:31 GMT  
		Size: 19.0 KB (18997 bytes)  
		MIME: application/vnd.in-toto+json
