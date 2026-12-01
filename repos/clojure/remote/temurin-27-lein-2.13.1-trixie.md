## `clojure:temurin-27-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:8c24e8e65251bbe3b040e111e24d698c6bfdf5c91dc21e026a9b54c03b70dc4d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:cc3eced779d4ddea0cbcbf2d45c15ef555221ec504a9c812d0f1c95d5db20daf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.5 MB (166480651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffd389f5013cb91fb7029252d48fa1e05b205fcfd98d4a24ad11572263800552`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:15:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:15:35 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:15:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:15:35 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:15:35 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:15:35 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:16:54 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:16:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:16:54 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:16:56 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:16:56 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:16:56 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:16:56 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d572bc04f80541ac19a3c5549c5a478a202e56b2e87f5250a91d5752b9f0ac36`  
		Last Modified: Mon, 30 Nov 2026 20:17:14 GMT  
		Size: 93.6 MB (93649653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d775e4216f8a4c3abf59ecba85efea3cba745a8eb2d3e4a833b09974fea9d9c`  
		Last Modified: Mon, 30 Nov 2026 20:17:12 GMT  
		Size: 18.9 MB (18905584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adcf96275b6b23e9a2908910dd72c8ac8cc0ceeacdf53cd201e1d6edcdc74e68`  
		Last Modified: Mon, 30 Nov 2026 20:17:12 GMT  
		Size: 4.5 MB (4515197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67850062895ae8c180d6075f312ad77329d2354509334efb7948c17b317e5a95`  
		Last Modified: Mon, 30 Nov 2026 20:17:12 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:8aff5ae8d40ccf828f743a735a06a4c4b871fe76c73b947d84cdd5a550788001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3807651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a9b861314fbb04c43a88b18a7473bea632d872f5c78465137f443eb3b83f72f`

```dockerfile
```

-	Layers:
	-	`sha256:4270386c4015f4bb9858479c685a1fa4e61c6d762b636cd6bdc05b3e8d8e3213`  
		Last Modified: Mon, 30 Nov 2026 20:17:12 GMT  
		Size: 3.8 MB (3789344 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3e347eb81a1c374894faf2e7384f194aa384ae1934252c5b48be2b89409eca5`  
		Last Modified: Mon, 30 Nov 2026 20:17:11 GMT  
		Size: 18.3 KB (18307 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:280f58cbae1297c6a385f1faa984e4e44b5f9d987bbbbd49a69a43ab7afed03e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.8 MB (165815130 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:241448e98db773c4e615e98383fd985b8bb457220c75930701aabffd1d4dd876`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:21:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:21:34 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:21:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:21:34 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:21:34 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:21:34 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:23:03 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:23:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:23:03 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:23:05 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:23:05 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:23:05 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:23:05 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f578f1382808ef40a2eb24c7b965490082b2426a42b66964d5841eede5aa86e2`  
		Last Modified: Mon, 30 Nov 2026 20:23:24 GMT  
		Size: 92.7 MB (92662992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71ebfe8a0980688963922c4c8547e4330fb273c56d5b33a6686b1858aaa6ccd7`  
		Last Modified: Mon, 30 Nov 2026 20:23:23 GMT  
		Size: 18.9 MB (18865914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e8af82bd618f044072cc22efb1c30657af304e822419eb7ecc5dd240bdc34dc`  
		Last Modified: Mon, 30 Nov 2026 20:23:22 GMT  
		Size: 4.5 MB (4515210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f082924b1ffe17528c99edec54d02d2f01d43f619bb95b839b4fb6849d34ba61`  
		Last Modified: Mon, 30 Nov 2026 20:23:22 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:76ab5c6c1d684162e6404fbc0afa609b8f533addfa5892394a4814024d135da0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3808008 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0dca1eb0be9e96913b690bcf98024c41b4033528bfb36debcb1b883642f3252f`

```dockerfile
```

-	Layers:
	-	`sha256:db13ab7d69fa1c6b31d1247e5f8b6beffab376a7a5b38114cd71e2df6eaeb439`  
		Last Modified: Mon, 30 Nov 2026 20:23:22 GMT  
		Size: 3.8 MB (3789581 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ba870aa154f5922a3ddf885c000e0d658a0a360cea41caa9e1602169602f84b`  
		Last Modified: Mon, 30 Nov 2026 20:23:22 GMT  
		Size: 18.4 KB (18427 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:6bf29328967fc7f39144d5afc39f2e0a5e23fc9a8df09fb5af6d6cd839624d1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.6 MB (168629748 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea21e466670824f523da0d88fad8fc90f977c18944aa27566ecdf9bfdce158f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:31:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:31:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:31:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:31:25 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:31:25 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:31:25 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:34:08 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:34:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:34:08 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:34:13 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:34:13 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:34:13 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:34:13 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3dfaab97c45e6b54ea8a6415a22441f6782f5797f8416668d929d413ec35c16`  
		Last Modified: Mon, 30 Nov 2026 23:34:51 GMT  
		Size: 91.9 MB (91933321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d04e70ee9dc147405f1565d2942ccf5f71ba3055090f0c1751fd9cd86143ad2`  
		Last Modified: Mon, 30 Nov 2026 23:34:49 GMT  
		Size: 19.0 MB (18950441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffd9fd0ae940bbf1b27bb69e68214f4c93a234eb4a2da64a840b28fab6150779`  
		Last Modified: Mon, 30 Nov 2026 23:34:48 GMT  
		Size: 4.5 MB (4515213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:043d8a2ddec5d0123cab2bb0f2c006c019a1e55d17fe4fcc0e28a9018cf0ceba`  
		Last Modified: Mon, 30 Nov 2026 23:34:48 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:9e2286ac828edb899be4b54076c44ab8002cbafe9fea5ac3ff6f570a5f972b7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3790765 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:671c42c931251518ab245b634e76d872d617fa29a1cf10c3d33e3e3ed4594411`

```dockerfile
```

-	Layers:
	-	`sha256:5615633df501a7eea08a9df501ea401eee15454e1fddecbfc4d0ef5a79c12d4f`  
		Last Modified: Mon, 30 Nov 2026 23:34:48 GMT  
		Size: 3.8 MB (3772415 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbdb822f2db5903540edea7495b2d7232176258722b7017533f9d26bef708cd1`  
		Last Modified: Mon, 30 Nov 2026 23:34:47 GMT  
		Size: 18.4 KB (18350 bytes)  
		MIME: application/vnd.in-toto+json
