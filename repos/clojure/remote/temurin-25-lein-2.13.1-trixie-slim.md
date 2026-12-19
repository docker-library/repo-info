## `clojure:temurin-25-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:80ad1a830b4e1a0814555e86afbe087750527e6120d9fd5241d585a3882f642d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-lein-2.13.1-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:fb042d1d18fa4949c580754003ef2af384a83b0192d3eb6341cbe1f0301848df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.8 MB (143804491 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c7313b3ee97d93baaf75a9af505c737682a13c59bfc054e13494d646ff16347`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:17:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:17:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:17:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:17:43 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:17:43 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:17:43 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:18:54 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:18:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:18:54 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:18:56 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:18:56 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:18:56 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:18:56 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a6ad7d316011820be87153cc372f92641794225fd99cd08b6e092e441d6fc6`  
		Last Modified: Sat, 19 Dec 2026 03:18:51 GMT  
		Size: 92.6 MB (92613944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30148978d3f773002718d2293e72caf8345939ba196138bfb11600a7e8042a1b`  
		Last Modified: Sat, 19 Dec 2026 03:19:35 GMT  
		Size: 16.7 MB (16744569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf85c28319c12d7d1cb771de94f623f2f2bd23f18ca38469cfdfa354f199ed7a`  
		Last Modified: Sat, 19 Dec 2026 03:19:35 GMT  
		Size: 4.5 MB (4515235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e00bd2ca91e34451f420247796a241ff425465b29ea6b77176142cf3725f0a5b`  
		Last Modified: Sat, 19 Dec 2026 03:19:35 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:323ae20a12fbbdf93d7c0c2db6b66fd2c35397fca2cf38a89d785912f8c3f026
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2391348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4e8f0970a113611a3f44fcbf889c9c6cbbfdaae87ad1e75add648c96a7b1124`

```dockerfile
```

-	Layers:
	-	`sha256:b0ba8827a359a903aa2371c5814a5a16a675349b0f07f44cec29b68138b4faff`  
		Last Modified: Sat, 19 Dec 2026 03:19:35 GMT  
		Size: 2.4 MB (2372352 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:80666a0c2f03aac05100d72c0ee1aa90c58de430ff93cad0baf0d5eb7a7b72cb`  
		Last Modified: Sat, 19 Dec 2026 03:19:34 GMT  
		Size: 19.0 KB (18996 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:341500eb8c1fbbf969c484f6bf6f89fedb1c8bede0d2deef35229ca3d8396f2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.1 MB (143066404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a207d8ec4592eab3aa7a96e1edb6485e0033435eaa267214c887efb98809e4c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:26:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:26:23 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:26:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:26:23 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:26:23 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:26:23 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:27:39 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:27:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:27:39 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:27:41 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:27:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:27:41 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:27:41 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2640bbef890440775f529ecefc754797575f8875a9700409076a865bc7c8fab`  
		Last Modified: Sat, 19 Dec 2026 03:29:02 GMT  
		Size: 91.6 MB (91553887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a509e19e824d59fcfa6eb1e2651f4dee0d21a78591bd06f57d6cb27b5bbb80d`  
		Last Modified: Sat, 19 Dec 2026 03:29:00 GMT  
		Size: 16.7 MB (16712108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c5f4574e77169c5fe07764aaf1fcc008e3bf22d6fa1e8cf1d28be12240718db`  
		Last Modified: Sat, 19 Dec 2026 03:29:00 GMT  
		Size: 4.5 MB (4515190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a0235adf5b7784156d32526c8c1f0b9b0b0794ca9075a5ad33e0369f81e2bc9`  
		Last Modified: Sat, 19 Dec 2026 03:28:59 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e2e869432b7eadd605a62b204fa484dc089cefb1ec1269d3d67fe060e940783f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2391152 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b24eecfb73ee328b46165022e820c065581f9966a79528eb315cb9ead196af9b`

```dockerfile
```

-	Layers:
	-	`sha256:541e268c79cd4a96aa47d225423d5a24475fddfe63efe5c8af09ab1b699eb087`  
		Last Modified: Sat, 19 Dec 2026 03:28:59 GMT  
		Size: 2.4 MB (2372011 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7003fffa84f203e2faa4fd1e0f56eaeb7097ba27156d68e9dd5dd44721a2b6fd`  
		Last Modified: Sat, 19 Dec 2026 03:28:59 GMT  
		Size: 19.1 KB (19141 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:60efccc49ad6d53318455f270752aa9af35c3cbd01b6fb678430adde0d38ec87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.1 MB (145067158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76499d7f9c69602eda26f69073493c4354e17104a347255e1daa7011f9fc8de2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:25:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:25:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:25:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:25:50 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 08:25:50 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 08:25:50 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:28:56 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:28:56 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:28:56 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:29:00 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:29:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:29:04 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:29:04 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3334fafbc70ce717a47f7bf04544e8782fb459bb67d06de6ac748b92f223855`  
		Last Modified: Wed, 02 Dec 2026 08:29:42 GMT  
		Size: 90.1 MB (90119598 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1455a611415cd7f26a36b497a0756c5772364f3f1e717a04f46d290f52bd1ed`  
		Last Modified: Wed, 02 Dec 2026 08:29:40 GMT  
		Size: 16.8 MB (16778783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dab33a6935650e6864899b371c5477959bc88c3a9331118ef30e754f878948c1`  
		Last Modified: Wed, 02 Dec 2026 08:29:40 GMT  
		Size: 4.5 MB (4515210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:387438f92a04347ac1964089ff826fb48de4c85acdcdf1d1633d3fbfeef181b3`  
		Last Modified: Wed, 02 Dec 2026 08:29:39 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b1a48eb1ed51cc2d6366ce2740660bcc1ead75002686c5657b718cf3879166a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2341326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e4ce0691483cd9349bce4c10cbbb562923207f0e6eb1aba9bf0e89d2c3eb73e`

```dockerfile
```

-	Layers:
	-	`sha256:c2d11e03ed7d31128f1ca6789ebda97ec6269b592e4ff13b72d2fa3b293097cd`  
		Last Modified: Wed, 02 Dec 2026 08:29:39 GMT  
		Size: 2.3 MB (2322275 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b4ed416da06922f4bc7efbf1d83cf5b644da279a80d5e8c51717b0fc04f940b`  
		Last Modified: Wed, 02 Dec 2026 08:29:39 GMT  
		Size: 19.1 KB (19051 bytes)  
		MIME: application/vnd.in-toto+json
