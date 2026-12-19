## `clojure:temurin-27-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:0e5fe3a36ade5c47a529887a52400ccbf2ae4bee1334af87d688bdee316a98de
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:053bc7e8424ac3978870c40e1b0e26223a03999cf6d78e0a2432b2333beff854
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.8 MB (166832258 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:043796f7b6957117315046a3f0b009615df7e21828a7feb9c857ade82df78571`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:18:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:18:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:18:11 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:18:11 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:18:11 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:19:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:19:19 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:19:21 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:19:21 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:19:21 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:19:21 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61f031a59f2f6c4100a016ddc174edf298f12986dd0aeb45db6455a307f8e90d`  
		Last Modified: Sat, 19 Dec 2026 03:20:05 GMT  
		Size: 93.6 MB (93649718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81089a7fcd0dd8b6527077e14163bed71b60feced57ee74c73553a6065d13439`  
		Last Modified: Sat, 19 Dec 2026 03:20:04 GMT  
		Size: 20.1 MB (20132624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ccb1037b2432f948e21b579c11ef55b8f461f967cad9fb00ff35b5785d3ee80`  
		Last Modified: Sat, 19 Dec 2026 03:20:03 GMT  
		Size: 4.5 MB (4515213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a26143a91fcc2088c20100c6db220b44a9cf9593b0729938a43d8fd4a727754a`  
		Last Modified: Sat, 19 Dec 2026 03:20:03 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:9fe7afd91991d504246fccf684c308ab7edca2b41d647021585fbf50f270fd75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4302283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7834673dcb2da1a34aea7f8edb9a496b3a21b618cfb838e8414ba9cbf97c5a5`

```dockerfile
```

-	Layers:
	-	`sha256:cbddb9ace379e8d48f11e588bd26ac8664ea6095cc43cef6b3f0103934945cff`  
		Last Modified: Sat, 19 Dec 2026 03:20:03 GMT  
		Size: 4.3 MB (4283306 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4cab421d614552a7771624426fb725fe2aa27e03765182ce2760a2a19396034f`  
		Last Modified: Sat, 19 Dec 2026 03:20:03 GMT  
		Size: 19.0 KB (18977 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:124a05425cb4c5492edf5f2fe35267ab63e6444f6a2db4ec996a2a667ade4e0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.6 MB (165577272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b362641c488313376d45ff0af57b99b28f3ef730d27b44326e77c65bdf64ebd`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:27:15 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:27:15 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:27:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:27:15 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:27:15 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:27:15 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:28:25 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:28:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:28:25 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:28:27 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:28:27 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:28:27 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:28:27 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c98ab773b48894b1d30d242b4986ebbc016b46f2976978e13b3d0fe51facf89`  
		Last Modified: Sat, 19 Dec 2026 03:29:14 GMT  
		Size: 92.7 MB (92662997 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beb3acb155b7ef443f836758db06dac8f29b65aa5ae12a6872ca4ae2ff7118a7`  
		Last Modified: Sat, 19 Dec 2026 03:29:13 GMT  
		Size: 20.0 MB (19966812 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67d3d736bd54e9e39f33439e3b2a3819fbc0ea6a88e894aeb1341a964f5c0ff6`  
		Last Modified: Sat, 19 Dec 2026 03:29:12 GMT  
		Size: 4.5 MB (4515197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25628ef9ad4bf3cfabe6e897d1f6b7abb538123534eb1018bb3ef302f7a1ac1d`  
		Last Modified: Sat, 19 Dec 2026 03:29:12 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:3ba5fd8b68444b49bdc7a6fb3d4406630f185b05050ff5dd3f9f88ad56995313
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4302064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f40abcf9810703dd227bb5fcb2c16442f4924ff6115f5261ed7a887fc3eab23`

```dockerfile
```

-	Layers:
	-	`sha256:dc47bc559cab67b6b340913a99ebfd0b1293dfbe77b890f910a88058aa28b014`  
		Last Modified: Sat, 19 Dec 2026 03:29:12 GMT  
		Size: 4.3 MB (4282942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d0b79c64a5e6b766b3e75a2437f08c66800d669ddfb6b55302452af3b056098b`  
		Last Modified: Sat, 19 Dec 2026 03:29:12 GMT  
		Size: 19.1 KB (19122 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:6c33d62bfdfa0828c1640876a743351a33e7ff7b47e7f4c37c9a002d1070fc72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.2 MB (169174200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fedf3547cd3f4e78c742412b79f2c8bbf9abf790583049fca3933541855647b5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 23:21:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:21:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:21:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:21:28 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:21:28 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:21:28 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:23:37 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:23:37 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:23:37 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:23:41 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:23:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:23:41 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:23:41 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c4c53f4227f64b683d481e800a3233283b5b820980db9cd50a40e6cd7167c0`  
		Last Modified: Mon, 30 Nov 2026 23:24:18 GMT  
		Size: 91.9 MB (91933301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed9551793dab05e48d606e3a6ae1177f58565f2d03b0df7cb057967cd7a57241`  
		Last Modified: Mon, 30 Nov 2026 23:24:16 GMT  
		Size: 20.4 MB (20356267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0955a57c9a7deb9718fff5def6bc8666d553d8ac475d0048dd234a27852010b8`  
		Last Modified: Mon, 30 Nov 2026 23:24:16 GMT  
		Size: 4.5 MB (4515199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbe6b6cbfe89c3fdeb4d760f9a1238c86f60ca01dbd32ec8134b18b682d2165d`  
		Last Modified: Mon, 30 Nov 2026 23:24:15 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:09d47637912e2e33197f7eb8f2bfc14f3db78aad4a2a263d91f1276d4cb959f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4255281 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22a6d65f37f08a150adf535bb11cfe72eb8bf3a807c369a8c06e1f52c2abbcc4`

```dockerfile
```

-	Layers:
	-	`sha256:267e3cf0b6a6a97fbebd94ec9a6edba770e67d052aeba2c2aec6bfbd1c6e620a`  
		Last Modified: Wed, 02 Dec 2026 08:33:46 GMT  
		Size: 4.2 MB (4236248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69b5a4a6098ee48a9e86c1c48d6ac6de2878ee52178ca67a1cc3d0443394ebba`  
		Last Modified: Wed, 02 Dec 2026 08:33:46 GMT  
		Size: 19.0 KB (19033 bytes)  
		MIME: application/vnd.in-toto+json
