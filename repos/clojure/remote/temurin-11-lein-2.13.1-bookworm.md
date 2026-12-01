## `clojure:temurin-11-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:b908176db22ee5189069124b775b4addcdc218865cf78e7645569d529a995441
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:63f1566ff759455b8d31020eb6f8601fade71763e44bb3480efb1d005e2c2915
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.1 MB (219130183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17441b894b5a84ebf0d46d2b90b1b8828578f09d449dfa86bff1e4e100dcae2e`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:10:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:10:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:10:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:10:25 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:10:25 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:10:25 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:11:43 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:11:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:11:43 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:11:45 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:11:45 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18572741b34d90f9d2a49f1e9734213522c824c0f8c380530e2eb4912f8d30a4`  
		Last Modified: Mon, 30 Nov 2026 20:12:07 GMT  
		Size: 145.9 MB (145945551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:526748fe2fadc96c5e7198b691102a043939d191a7bfcd31a7b3425572d81697`  
		Last Modified: Mon, 30 Nov 2026 20:12:04 GMT  
		Size: 20.1 MB (20142997 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c054033099dd8ade9337c432c42b56f3ebff67617aac5ef5969b91f644835fd1`  
		Last Modified: Mon, 30 Nov 2026 20:12:03 GMT  
		Size: 4.5 MB (4515224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:d4f926618819f8b6bc6c51230b2ad41bdbff285339b27324f6eecf1f4c333205
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4323864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd61806f795bdea85a37cb1dd50964366a7228d5af0c31692fcee50cf601d242`

```dockerfile
```

-	Layers:
	-	`sha256:0e1d547aa0326c5153327ddba25e73f3a6d0ed6aff66715548485cb163a65ed1`  
		Last Modified: Mon, 30 Nov 2026 20:12:03 GMT  
		Size: 4.3 MB (4307520 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ddc21f447fac7231ac967f01f8d12cb5d9e402dbfd3725cb86ba16fc18c718e`  
		Last Modified: Mon, 30 Nov 2026 20:12:03 GMT  
		Size: 16.3 KB (16344 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:43bd6ec2e7fec3ecf76749bdb24de19c260bbef7fce4fd471ee4ca196edb60ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.6 MB (215567668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:437d47f6557091bfb631fd48b1e5be905eb0fba3c556fdc7c0dc866ee47eae0d`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:04:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:04:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:04:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:04:21 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:04:21 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:04:21 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:05:43 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:05:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:05:43 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:05:45 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:05:45 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:743354e8eb3c882188cbb702e2bc4f358b5a9ee84223ed3daada31b54a94f2b3`  
		Last Modified: Mon, 30 Nov 2026 20:06:06 GMT  
		Size: 142.7 MB (142663861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:752c68432320aaf4e7e27851c64f89675dce3472d35f069240a8cd89bc36b9f7`  
		Last Modified: Mon, 30 Nov 2026 20:06:03 GMT  
		Size: 20.0 MB (19976282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d702d2078b4c2bb1b2f7ca5697701fcef34ec1f861f6c1797c972bc212c2849`  
		Last Modified: Mon, 30 Nov 2026 20:06:03 GMT  
		Size: 4.5 MB (4515232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:96673f053c401265480dd5a8a608306599542c877965a088684d14fab2d1cbda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4324218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81c295cdd68bb9ab98beb07bd915dbe9da238ca85d4565970b5bd5c1702d2d58`

```dockerfile
```

-	Layers:
	-	`sha256:cc13a3e58bef899c7166158d0663b29e205b32ccd1dd4f978740faf68e0f77a9`  
		Last Modified: Mon, 30 Nov 2026 20:06:03 GMT  
		Size: 4.3 MB (4307753 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86e2efd581695d988783d31b0622bb84ce704bbd7414f616dde37fb4529f7f0c`  
		Last Modified: Mon, 30 Nov 2026 20:06:02 GMT  
		Size: 16.5 KB (16465 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:afdcca7d7cee06817e0b44f2d04d5080f50f2bda799c67fc2ae668894d59a6d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.6 MB (209556490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4eb2cedf5fa485af73e0fb1fab80064f4bdc86b3820f51ba37d84f18b332f01`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:44:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:44:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:44:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:44:27 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:44:27 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:44:27 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:47:49 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:47:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:47:49 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:47:53 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:47:53 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15c8bb25b73191121aa18b59159e6d1b8fa9f79539e8c2ccaca49d3f31070a15`  
		Last Modified: Mon, 30 Nov 2026 20:48:34 GMT  
		Size: 132.3 MB (132316316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:429b84d9f7bf98824f8a157795f91e0c92f3332643cf10e8ccae0ce0bca242c6`  
		Last Modified: Mon, 30 Nov 2026 20:48:31 GMT  
		Size: 20.4 MB (20356406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3694b084611f9065952540acffcac2aa0447fbcd281be8bc360a2b88befaed61`  
		Last Modified: Mon, 30 Nov 2026 20:48:31 GMT  
		Size: 4.5 MB (4515232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:24000297a602977567c5313eea4a04d27746bfa05f3ea254784d2341ac221536
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4323907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:366d2889a6e4f1aeec3fafd61461d6651bb6cbd791410e76d8835d6fcd3bb185`

```dockerfile
```

-	Layers:
	-	`sha256:90dbb9ead481b3d528a95d28e3b872e9e8732b9592622c8e2d61d321b8a01c43`  
		Last Modified: Mon, 30 Nov 2026 20:48:31 GMT  
		Size: 4.3 MB (4307520 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:618d5410817dae55912cbfabd3175a208228cf4e2b75340847cd5345de7c49d0`  
		Last Modified: Mon, 30 Nov 2026 20:48:30 GMT  
		Size: 16.4 KB (16387 bytes)  
		MIME: application/vnd.in-toto+json
