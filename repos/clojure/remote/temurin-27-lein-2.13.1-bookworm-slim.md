## `clojure:temurin-27-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:2b86be1aec033525dc166917f57bcc0cddf3ac827c55df6f643a7d8894b5b8cf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:e6ea10c9b10bdb50f16b80c420ae40621acf9cdcea9ab23b40aa4b3b0abc2da4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144499203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a31b76b920ccc52ac61c782260ec73f4d9ff9d2ebdd05083a15579987e06134`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:15:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:15:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:15:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:15:26 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:15:26 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:15:26 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:16:44 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:16:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:16:44 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:16:46 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:16:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:16:46 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:16:46 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5abc7eddcf7e65e340021a5409c4525dde8761f1d2d9e769c0d0a296fe5e495c`  
		Last Modified: Mon, 30 Nov 2026 20:17:04 GMT  
		Size: 93.6 MB (93649635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c86a3312d729e4759f61c8fba9567468e00b30d68a96f1cb651d058ab0bfcab`  
		Last Modified: Mon, 30 Nov 2026 20:17:02 GMT  
		Size: 18.1 MB (18085458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f478e255dff2596968789c25bf5cedfb412a22d5e1fc8f488f5fcb7ae045c67`  
		Last Modified: Mon, 30 Nov 2026 20:17:02 GMT  
		Size: 4.5 MB (4515223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04680e0387b8c292baa156cf354cf0841b6386ed5942d5ad495abbdc22251a88`  
		Last Modified: Mon, 30 Nov 2026 20:17:02 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:079ba04e92e567f07f54a27ce262276f08d2eba9c369c3b11556c77f4b6a4dac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2718331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25d4b150b4a42ba07e5e560f43ce46fed35316e96a831cd6c01fa69cd849b188`

```dockerfile
```

-	Layers:
	-	`sha256:453754e6679a55553d04f656036e30ed1fcd5741bb1b73f6149280cf102df1e0`  
		Last Modified: Mon, 30 Nov 2026 20:17:02 GMT  
		Size: 2.7 MB (2699969 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5cfafca58ed3a1c5e4e41081f3c275f9fe58d12a3076941da27116bbe11f80e`  
		Last Modified: Mon, 30 Nov 2026 20:17:01 GMT  
		Size: 18.4 KB (18362 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:0493f4c1a783eee53a07be307e3508bc28f28bf4387989717eeafc19122c99ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.2 MB (143239093 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fca9b84db62237c953232afc4d665dc456c4cc81801f8187fe97b9611420597`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:21:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:21:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:21:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:21:33 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:21:33 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:21:33 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:22:50 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:22:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:22:50 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:22:52 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:22:52 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:22:52 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:22:52 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20f3cca74718139882a290b828ad73d1ce4e275c24d6a8eb8dddf7ecc4073db1`  
		Last Modified: Mon, 30 Nov 2026 20:23:13 GMT  
		Size: 92.7 MB (92662935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d68dcee5715cdd5ea7004e155862c3908a59af0812ac78335f12de36454376c`  
		Last Modified: Mon, 30 Nov 2026 20:23:11 GMT  
		Size: 17.9 MB (17915749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab27b999ba3838f81d5e4281ee55a0623d8f4f95b25a9457ea79e8c1baf2dea5`  
		Last Modified: Mon, 30 Nov 2026 20:23:11 GMT  
		Size: 4.5 MB (4515173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bebf208c58ae40ecb3082b435c5db47c25c5a0b85618864f5382f7ffd2ce5ea`  
		Last Modified: Mon, 30 Nov 2026 20:23:10 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:19c1bc78fd2b8136e2b84e4c700c82d776d7ebbd7c4a8a3e27fef667e1dc2229
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2718064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c3734db177e4c759aa598dd19adf7bfad21596124353394d4fb50b846c60356`

```dockerfile
```

-	Layers:
	-	`sha256:6fb3475f01ea40abd2af72375fdd30ca7593af2e31224328d248220429f05661`  
		Last Modified: Mon, 30 Nov 2026 20:23:11 GMT  
		Size: 2.7 MB (2699581 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8a68d1588a81c1323448f87682847510f7857982da58945e0aaa3243a0c3ad9b`  
		Last Modified: Mon, 30 Nov 2026 20:23:10 GMT  
		Size: 18.5 KB (18483 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:6a3e4514e91f8fe6833290c6d7f05f1ef6e025f0b8dde40932363c3d94bf0255
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.8 MB (146822443 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16cfbf17f13c99d856c592bc72dad6e80e72b71736fffa8f03bb60953e0b3865`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 23:24:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:24:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:24:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:24:33 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:24:33 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:24:33 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:26:50 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:26:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:26:50 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:26:53 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:26:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:26:54 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:26:54 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84ada467e15cfebf01bdaba8cddd0a4b267eefadbe3fcbec0e179b4711d3dea1`  
		Last Modified: Mon, 30 Nov 2026 23:27:30 GMT  
		Size: 91.9 MB (91933301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:629e1ef3383ba500faa22b233f685cc66b08c4d62b5e8105acaa61772d87aab5`  
		Last Modified: Mon, 30 Nov 2026 23:27:28 GMT  
		Size: 18.3 MB (18279493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaffbc631c847046ffa7faf8800552539377fabc2812a1a52f69b960780b133`  
		Last Modified: Mon, 30 Nov 2026 23:27:27 GMT  
		Size: 4.5 MB (4515217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11d47ca293b2e615021e3a49c6c9a283cd957cb2df7437628d518b78e161b56`  
		Last Modified: Mon, 30 Nov 2026 23:27:27 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:85762a79f900d0e4c1335868861de908e5a411336482ae741aac3b78e8bc5b8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2702283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76d65295fae16ccb0699d876f94313fe62c4d3a3cfbd73adac26f1b384fc4814`

```dockerfile
```

-	Layers:
	-	`sha256:99a72d11bd6f00b89aa6c4792ace15332176f9de62017fc169bd99a1c8fd1782`  
		Last Modified: Mon, 30 Nov 2026 23:27:27 GMT  
		Size: 2.7 MB (2683877 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb07b0d9cac9fe74ea0e3095392619ea45f81fe2092363e3fbd0021d2ef93d68`  
		Last Modified: Mon, 30 Nov 2026 23:27:27 GMT  
		Size: 18.4 KB (18406 bytes)  
		MIME: application/vnd.in-toto+json
