## `clojure:latest`

```console
$ docker pull clojure@sha256:c5cd027e38de017bd1d6a0d548036aeaee38f363e13b7cb08445e3229c03b7a2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:latest` - linux; amd64

```console
$ docker pull clojure@sha256:c08d5eaabe1e3a1bbd15065811c04db16974ae42321f5e884cbde318618eec41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.5 MB (238471142 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c1dfc65ba19756f1f946520fa61e4efc4169a015255b3b12656f58cbae4e79c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:08:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:08:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:08:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:08:27 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 26 Dec 2026 23:08:27 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 26 Dec 2026 23:08:27 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:09:35 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 26 Dec 2026 23:09:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 26 Dec 2026 23:09:35 GMT
ENV LEIN_ROOT=1
# Sat, 26 Dec 2026 23:09:36 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 26 Dec 2026 23:09:36 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:09:36 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:09:48 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:09:48 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:09:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:09:48 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:09:48 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b005ab808e3317cdfbe9987a3a9e4b915ca1d030e1cb895a463d7bfd2bee6c31`  
		Last Modified: Sat, 26 Dec 2026 23:10:35 GMT  
		Size: 92.6 MB (92613933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebe4ed825ed9d0a75d9912278bfce50a7be3ddf207ca9f4292c8c8ea72699f7f`  
		Last Modified: Sat, 26 Dec 2026 23:10:32 GMT  
		Size: 20.1 MB (20142619 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a48a83258bf3d3d404f498439d0d93d9c1f5237a2f9ec5bb84891433e21733c1`  
		Last Modified: Sat, 26 Dec 2026 23:10:31 GMT  
		Size: 4.5 MB (4515183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e137e6a9992955c8fb2dd7ea096e2004a8696f3a855dc1b3d2d70b76cc428a4a`  
		Last Modified: Sat, 26 Dec 2026 23:10:34 GMT  
		Size: 72.7 MB (72664056 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40ff875e9fdecbb4b0ab71e0d55a78823ece5244cbf6680cddea009489a4772`  
		Last Modified: Sat, 26 Dec 2026 23:10:33 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368eec5c1bf0c4be6e4f2b5b6f5e6cc25e47ab9c96ceb0d6537feb69864413f5`  
		Last Modified: Sat, 26 Dec 2026 23:10:34 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:b3ae784fc044f719a1c56781ed0ab26464032b7d2907ee337b63c3b67bf84847
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7528111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88e4c597b7c324eec1bd0233c3ba7cca62321a60444a2c087b58556922d80653`

```dockerfile
```

-	Layers:
	-	`sha256:49844baa4361dc3590de92a2b37fe8437ca23a979476aa73127e45da57e760e2`  
		Last Modified: Sat, 26 Dec 2026 23:10:31 GMT  
		Size: 7.5 MB (7502540 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8fbe8fda1b997475efabd13167065995180b98445b1d1447f17035a35d81360d`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 25.6 KB (25571 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:latest` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:9802518393a6985d4a8c7fc1307624a3b9df232b5b99c0da6cd33d9a2c79b231
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.3 MB (237299756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36c052f15d559cbdfe0f06b36c22addd64325ccb7bc55518fb124f8181fffaf7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:14:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:14:13 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:14:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:14:13 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 26 Dec 2026 23:14:13 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 26 Dec 2026 23:14:13 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:15:25 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 26 Dec 2026 23:15:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 26 Dec 2026 23:15:25 GMT
ENV LEIN_ROOT=1
# Sat, 26 Dec 2026 23:15:26 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 26 Dec 2026 23:15:26 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:15:26 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:15:40 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:15:40 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:15:40 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:15:40 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:15:40 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aff55992994862c1d0d7ecf4d6a09e5dc505ebd1e1639023b2fed5a9948c0928`  
		Last Modified: Sat, 26 Dec 2026 23:16:32 GMT  
		Size: 91.6 MB (91553917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fad58ce7bcfc0780303dfa5c2488c55aa72cedcf77b56f52a6939fdcbb46f436`  
		Last Modified: Sat, 26 Dec 2026 23:16:29 GMT  
		Size: 20.0 MB (19966917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7adfbc4613cdf387510f87472d41786218511e8ec15fccff5305dd9af189d6c7`  
		Last Modified: Sat, 26 Dec 2026 23:16:29 GMT  
		Size: 4.5 MB (4515181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ec723ef70121130ff67f36345beb51549bd9d783ecc21fd7ca11fa04f0a7c1d`  
		Last Modified: Sat, 26 Dec 2026 23:16:32 GMT  
		Size: 72.8 MB (72830828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c035ddf0c1c53843bbdfa16da226483955021923685b2d612728e310d9e8c94`  
		Last Modified: Sat, 26 Dec 2026 23:16:30 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a7e53df6af88a326d73432594d77c8035f7243c657dac1967fd25c9fa06715`  
		Last Modified: Sat, 26 Dec 2026 23:16:31 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:681be160ee5cf3e5082d6b2994f530c44ef051f72ef56126b9a0993fa4212682
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7533971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4d826a7eae591c19008ad7b54861ddcd797f65d74f9fcdcf55a967d0f357cbd`

```dockerfile
```

-	Layers:
	-	`sha256:99664aa4b766ba578e515e7840a9d7d2acdb2df4620d6b65c299fd491ac8cd71`  
		Last Modified: Sat, 26 Dec 2026 23:16:29 GMT  
		Size: 7.5 MB (7508276 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01dcbdd6d61fbf9c1c4a796b45e123d12e6186a1119e7bada323332df37f47d4`  
		Last Modified: Sat, 26 Dec 2026 23:16:28 GMT  
		Size: 25.7 KB (25695 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:latest` - linux; ppc64le

```console
$ docker pull clojure@sha256:6361cb4f6fd5d1786a39c10cc85804e91f1c64b5938e5d9c387201172377cf53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.6 MB (245640386 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0930fece2e5df0de499e74736616b376a78f3f6cef6292b3cdc8e60a7ad4cf27`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 09:55:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 09:55:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 09:55:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:55:26 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 09:55:26 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 09:55:27 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 09:57:55 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 09:57:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 09:57:55 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 09:57:58 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 09:57:58 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 09:57:59 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:38:50 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:38:51 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:38:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:38:51 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:38:51 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af1dc1c74d5efb29579b5ed2d14d7397d156f731852d83dcfc881f18870dc8cb`  
		Last Modified: Sat, 19 Dec 2026 10:00:15 GMT  
		Size: 90.1 MB (90119584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b560e98cf1a512a341f9fe416f205da7088b3f97d1534a76ed332d82abb9712`  
		Last Modified: Sat, 19 Dec 2026 10:00:01 GMT  
		Size: 20.4 MB (20356291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56edaac0a7175eb35f190273775ae2ae31b29aa857f068a1ee9b3844cea427f4`  
		Last Modified: Sat, 19 Dec 2026 10:00:00 GMT  
		Size: 4.5 MB (4515215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6917ed2a2c0a948139439f3bbb5345c2fd6513ed44ee443952bf16c25ff6fac`  
		Last Modified: Sat, 26 Dec 2026 23:40:42 GMT  
		Size: 78.3 MB (78280927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb757ac8b6e4d6fe962814ea9d406ae3885c6e5f4585616a718d331007996827`  
		Last Modified: Sat, 26 Dec 2026 23:40:40 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a34df402e8972986549420a49df2a6bed32ea5eb6951ef79bde146e0aad6080`  
		Last Modified: Sat, 26 Dec 2026 23:40:40 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:7f876e414ca00717e2cad9a882497803203538f4e811f4dbb9efc2ec79bcd1dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7514141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:477a646dba69101208ba6d7313cd9591d8d48e0502a53c57fa6ce6cee1d00440`

```dockerfile
```

-	Layers:
	-	`sha256:6faefd14f3f00b45344528538a986b7fb0419165dec0f85a4cbe0ddd15f1d819`  
		Last Modified: Sat, 26 Dec 2026 23:40:40 GMT  
		Size: 7.5 MB (7489483 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d110af1f3648f33df6556bdbb378b4c80140f3394ab201ef2e6f62a74faf9539`  
		Last Modified: Sat, 26 Dec 2026 23:40:39 GMT  
		Size: 24.7 KB (24658 bytes)  
		MIME: application/vnd.in-toto+json
