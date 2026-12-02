## `clojure:temurin-25-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:bb4820f83d7a14ec1f614e6b370130221351e6de4f0506ead39ddd4a221e9399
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
$ docker pull clojure@sha256:310e22cb472ba425f28c502fdf4bdf4fdda012275fa227fc4818465028b6ad82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.7 MB (143724863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:873463bb8329dd4264485adc8300f8fd98adac43121e986404154a85d4ee3ee2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:34:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:48 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:34:48 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:34:49 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:02 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:36:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:36:02 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:36:04 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:36:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:04 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:04 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:029307a3025ffe81d95c60b70bb8cfd0e7ea25c4ab7b1aeac221298f0fa0f554`  
		Last Modified: Wed, 02 Dec 2026 06:36:25 GMT  
		Size: 92.6 MB (92613942 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf24e1a46b295f1e319b757e03c5cd8e6c402710b70eb91ab78f9fdb452be015`  
		Last Modified: Wed, 02 Dec 2026 06:36:24 GMT  
		Size: 16.8 MB (16752610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9f40ccdc9fc87bdf4ff6c0d75fddc4f4306ab362b8c5e46657c58d262d48654`  
		Last Modified: Wed, 02 Dec 2026 06:36:23 GMT  
		Size: 4.5 MB (4515203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a07688f3b44bb7e4ec4476e976d80362d002d736e55b581eb1dd236943985726`  
		Last Modified: Wed, 02 Dec 2026 06:36:23 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c7f0a17032c7604960966f13fd056fd1de40a08c6734ccface9358996ddf1a79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2358828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b87d1a6b463444b505f908ae496ae10a60acdd32417c860b75b17191ce3d374c`

```dockerfile
```

-	Layers:
	-	`sha256:1bd1be99a6b3da83da684bee3d062df3d81e4ee36294408e0899c23daab209bb`  
		Last Modified: Wed, 02 Dec 2026 06:36:23 GMT  
		Size: 2.3 MB (2339832 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d76683a31477877d8e8fdc8774b42aba36097680c6bdaecfdeb73a6dfb0c872e`  
		Last Modified: Wed, 02 Dec 2026 06:36:23 GMT  
		Size: 19.0 KB (18996 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:b14d62f85aec25be64e170957f960b6d7ba803a239ab4cd4879897934c2eedfa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.0 MB (142986142 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11d30a39b9f734c6ece6250f9f1c68a6a8785a7dc1e5223d80ef27c68fb93844`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:35:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:35:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:35:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:35:09 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:35:09 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:35:09 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:26 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:36:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:36:26 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:36:28 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:36:28 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:28 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:28 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:888e3bcfa52f3a1ee66f55ca0cbcc9118c8404d9b6b15baf0e2b801ff165f954`  
		Last Modified: Wed, 02 Dec 2026 06:36:47 GMT  
		Size: 91.6 MB (91553994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a5826dc3b215bee0601249929fa709c315874f6f667798256d96db2790b8a86`  
		Last Modified: Wed, 02 Dec 2026 06:36:45 GMT  
		Size: 16.7 MB (16717974 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24906d7ba6d99e50043ce48aad856e13a97c835b917c7a32fd99a08b67a83efa`  
		Last Modified: Wed, 02 Dec 2026 06:36:44 GMT  
		Size: 4.5 MB (4515211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7edd6676f844f2ce47b38b0afd4059f074625d00474998f7fe0b683bbb5a666a`  
		Last Modified: Wed, 02 Dec 2026 06:36:44 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:03831aade244cecebd94cb00f9ad55c24377dd3353631acc09dafbfe89f4fb3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2358604 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:20d32cefcea1209f34c82ee5e83e79070240c40cd6f77f557ab4fbe6bb9cb44f`

```dockerfile
```

-	Layers:
	-	`sha256:e888d181ad4e57c66d9030504f882fac2a2301030afe8db08e6668e0c9b37538`  
		Last Modified: Wed, 02 Dec 2026 06:36:44 GMT  
		Size: 2.3 MB (2339463 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:80ab3c59ee26526003baa5631d61a3e92565d91334fe304a14e13b1aa373b67a`  
		Last Modified: Wed, 02 Dec 2026 06:36:44 GMT  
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
