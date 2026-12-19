## `clojure:temurin-21-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:77b0bb091e33b509d344b50d9145811c70df7427f24f06817e1b9e3557b756b0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:c9aef94a01006e22121b8dacb8b28f1660e265eb9e84271ca3c9ef479b00071e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.3 MB (209283016 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:594cbac7a21355cdc1db43f5d3dd2f06ea4b5b17d07668aa2b38ed4a648cf0c7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:15:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:15:44 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:15:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:15:44 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:15:44 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:15:44 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:16:52 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:16:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:16:52 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:16:54 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:16:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:16:54 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:16:54 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2810d97996300ef049b6d76edcc53417d19c7b86bbb0a8c70b7dbe2f46f02737`  
		Last Modified: Sat, 19 Dec 2026 03:17:42 GMT  
		Size: 158.4 MB (158440937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d27732fae9f2356f764fe0f8156bc17b9e32a1251748a82d086f5effa03d378e`  
		Last Modified: Sat, 19 Dec 2026 03:17:39 GMT  
		Size: 18.1 MB (18072144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd6ca17461aa52576783d52aa323a02bd4ed2619b94e359971deafccfbaabc01`  
		Last Modified: Sat, 19 Dec 2026 03:17:39 GMT  
		Size: 4.5 MB (4515223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eab4b1301d7c6cba903dc72a5d682e6a54331213c7a73b61c5a75902574b6ee`  
		Last Modified: Sat, 19 Dec 2026 03:17:38 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:89764d3a148dfa94946012bcc751be95cc104a91120befc67b029bcd8d1af17e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2787809 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2439485efc67f77d5c566014955f08b6ba6e36f92cbf4004e525bb698f294ff`

```dockerfile
```

-	Layers:
	-	`sha256:c0b3fc1aec599ebb3a73da6ba70754d39b97ef01bc8d98ae78e658db4464fcdc`  
		Last Modified: Sat, 19 Dec 2026 03:17:38 GMT  
		Size: 2.8 MB (2769441 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e46d2a709d3d08dfeeb399ace24e30720e9d9d8c5ba684743d8edd0fffba9c6c`  
		Last Modified: Sat, 19 Dec 2026 03:17:38 GMT  
		Size: 18.4 KB (18368 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:ba42a051b9553c121cbc990017ee4e2bb4143d8cf39ea4b6b8fdcfab6e21b95a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.3 MB (207297170 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be890ea6e769e077c378ae783afa04c0b5ede2e22a82bb78d155c28ad891144e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:23:59 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:23:59 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:23:59 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:23:59 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:23:59 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:23:59 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:25:07 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:25:07 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:25:07 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:25:09 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:25:09 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:25:09 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:25:09 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af68e01791c23f70214f27e57bae85160fe6c616016669ff472a5776bec703a7`  
		Last Modified: Sat, 19 Dec 2026 03:26:08 GMT  
		Size: 156.7 MB (156720639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39c3e8009140ad42862ddcc86e777ae818e01d7a434cc19ec637621778e95fc`  
		Last Modified: Sat, 19 Dec 2026 03:26:06 GMT  
		Size: 17.9 MB (17906285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1d74cc7eedc20d386e9a82c9730ed146ed8da62816b89f87a42f6270a51d277`  
		Last Modified: Sat, 19 Dec 2026 03:26:05 GMT  
		Size: 4.5 MB (4515203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd893460edb9859504bab2e9c2e09d2b6d17af53e644d5dd4e9fe7d1e8093dd7`  
		Last Modified: Sat, 19 Dec 2026 03:26:05 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d97be3ec92bfba2cbd927829ac4b8172af1f028556b1d3670663610ccaaf79e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2787546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c46b265dac9f2ccd841c5cca65bd93413d3320a7e7cc0bf6ba1c944f3b1b9f5`

```dockerfile
```

-	Layers:
	-	`sha256:44389a1acbfb98c49e861adb0a7e2c1b3ab39792364b365be7b31752a8efdaf5`  
		Last Modified: Sat, 19 Dec 2026 03:26:05 GMT  
		Size: 2.8 MB (2769056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c5ea125395beaecfe14aa2d93442e5566f33f7a032f871f02134c270be005a1b`  
		Last Modified: Sat, 19 Dec 2026 03:26:05 GMT  
		Size: 18.5 KB (18490 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e1c082374835c1235632c12d65c41dea72691231dca6a4fd9169e9e9ffef3a3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.5 MB (212485059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aae327d5641ec35af7a7a20a730ed1c439f62a3decebc3e1515fa507a33ea021`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:47:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:47:01 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:47:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:47:01 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 22:47:01 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 22:47:02 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 22:49:23 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 22:49:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 22:49:23 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 22:49:26 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 22:49:27 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 22:49:27 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 22:49:27 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0eceb121731e51f92a26c4612289c4659679c177fcfb6f9abf5d28637835ee`  
		Last Modified: Mon, 30 Nov 2026 22:50:10 GMT  
		Size: 157.6 MB (157596500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905ae613632857956373bd8422e39629f1be86de8941e9fbf3d7e253a7218173`  
		Last Modified: Mon, 30 Nov 2026 22:50:07 GMT  
		Size: 18.3 MB (18278907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d41bd5c48ef9edb5dde0f3eafe0ac126b19b456755c7c010d498739d7f7782d`  
		Last Modified: Mon, 30 Nov 2026 22:50:07 GMT  
		Size: 4.5 MB (4515219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a576efe6cf797f1852e77fe7a9d8b9ba0e43ea67a35caff5a6580cf7ca9b5d3`  
		Last Modified: Mon, 30 Nov 2026 22:50:06 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:48df31b125f99594c4a202bdc006f2169c2ecff65e9bdeed76ff70e813094136
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2757175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c78cbbc2ffa88945dac0165b23ca59a59cd2ef5ed8212a996254464f66743012`

```dockerfile
```

-	Layers:
	-	`sha256:b8b1722639ffe38d462a388d5ae874296866ea35c1d18624422625a8f1c84c1b`  
		Last Modified: Wed, 02 Dec 2026 08:18:23 GMT  
		Size: 2.7 MB (2738762 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a3a77421e016be5428eeaca41f1bb4781caee1670129fd889ada2694e7c430b`  
		Last Modified: Wed, 02 Dec 2026 08:18:23 GMT  
		Size: 18.4 KB (18413 bytes)  
		MIME: application/vnd.in-toto+json
