## `clojure:latest`

```console
$ docker pull clojure@sha256:b031ed8c1a307d1a1c93efb06b8ca1830d4b8ca030aec699e8b7d97b3cbf408d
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
$ docker pull clojure@sha256:2f7c9eded457d1ae4b5ee284174b725680697068d0bccf9f4c67599fe8e18a11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.9 MB (237886838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d84493ceaf5378d89b47b680bee2bb67070afe870791d34add0f18c695ba8bf`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:29:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:29:58 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:29:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:29:58 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:29:58 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:29:58 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:13 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:31:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:31:13 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:31:15 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:31:15 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:31:15 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:29 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:31:29 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:31:29 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:31:29 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:31:29 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3e391689d9eef43a728a508de90376931ca3489a3cf91852f284d4f3d761100`  
		Last Modified: Wed, 02 Dec 2026 06:31:53 GMT  
		Size: 92.6 MB (92613942 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30ec194ff394d66e118b738ac8ede4af562c4eb7dd76794e8be6c10248f93040`  
		Last Modified: Wed, 02 Dec 2026 06:31:50 GMT  
		Size: 20.1 MB (20143148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:801ad1f4821fde7d34e5e1bf4c65911c6d571c711eca37403e2ba6f149f1ec6c`  
		Last Modified: Wed, 02 Dec 2026 06:31:49 GMT  
		Size: 4.5 MB (4515189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa938a12ae1738f85d2b8c52c989541d699c48bdb7111160c9fe0604b9b58ac2`  
		Last Modified: Wed, 02 Dec 2026 06:31:53 GMT  
		Size: 72.1 MB (72086608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8501fd0e6399f8636ad0664da9770045e8e2614077ca67f82f2673a3794bd25a`  
		Last Modified: Wed, 02 Dec 2026 06:31:51 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:609302b2b5756cee2275ff97ea74a957a4a19be522b2dbeb6b6dfd561915c6ba`  
		Last Modified: Wed, 02 Dec 2026 06:31:52 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:41f8fb56889abdb939369d992c6e648311b50c498727809c9d5699a8e1f01f06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7465280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aa47b72a493ca0f80575c9281587d4062b7be22bda961a6a7c2b8a01370dd19`

```dockerfile
```

-	Layers:
	-	`sha256:1af22400c579acb4e3c1a95aa5cb3905c7e47730e814bf272ae48060edc9968f`  
		Last Modified: Wed, 02 Dec 2026 06:31:50 GMT  
		Size: 7.4 MB (7439709 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c0bcd83c6fc3ea85c2249b823d13aad17f5b219e9ec04cdec8a642585b507708`  
		Last Modified: Wed, 02 Dec 2026 06:31:49 GMT  
		Size: 25.6 KB (25571 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:latest` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:ab9a8bad52f1c265178593e6c7979522061da08c536b4a1110d49d68b1661878
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **236.7 MB (236718257 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bd7b28fc9b893626580763a4f80ef03281167026f0600090a15d92e13ef4a13`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:30:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:27 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:30:27 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:30:27 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:36 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:31:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:31:36 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:31:38 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:31:38 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:31:38 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:52 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:31:52 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:31:52 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:31:52 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:31:52 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69affa42c6b4743eaa5c1d032a0fe475ba6f99f585c37c6c86d521658fa40043`  
		Last Modified: Wed, 02 Dec 2026 06:32:15 GMT  
		Size: 91.6 MB (91553968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90163d51af005a99d283f3a4be2e68620e24e30c9d3dffb0e878e26e862817ed`  
		Last Modified: Wed, 02 Dec 2026 06:32:13 GMT  
		Size: 20.0 MB (19976274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d657844d3c0166fc98e50a88dc157a7a179e2ecf679743bc55910dbae22a0da0`  
		Last Modified: Wed, 02 Dec 2026 06:32:12 GMT  
		Size: 4.5 MB (4515191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1a95397d3b2c026675f4ee3c855ca4b53db4c7e3ba315426284bc03d5a0945c`  
		Last Modified: Wed, 02 Dec 2026 06:32:15 GMT  
		Size: 72.3 MB (72258989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75e018298b500e653e569d60e6015b84b20b349c942f2cbafc8c956df898968c`  
		Last Modified: Wed, 02 Dec 2026 06:32:14 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08348ef3b696d51f70b89baa730bea08992d012410e10a6d9581f23576f5bd89`  
		Last Modified: Wed, 02 Dec 2026 06:32:15 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:5d7e2c481687f2bdf97d380ebe76e0efa8f087da45f3f53a5a0c892e1640b611
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7471139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04f51f13e98d9102fad1294cfffcf3156ec57e0953768e8c767e57c73ec96d42`

```dockerfile
```

-	Layers:
	-	`sha256:bc4919ffd52fc9b756f9fb965e0763507e48178724f0e18bdbe1f90a8a3f3835`  
		Last Modified: Wed, 02 Dec 2026 06:32:12 GMT  
		Size: 7.4 MB (7445445 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2dd9abbe2ece3656655eb132aaff95069d48627f05a9f3870e34cef3d67d6a4`  
		Last Modified: Wed, 02 Dec 2026 06:32:12 GMT  
		Size: 25.7 KB (25694 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:latest` - linux; ppc64le

```console
$ docker pull clojure@sha256:9ab4d26bf2b1230a6d4a3b70263e2441bf0c6d21d57ffc580c4aebf9a7b51348
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.1 MB (245066520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:830389ea2bfe5fb8664ba55173f93ec78aae7b38ef2f7481fbe093885635611e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:49:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:49:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:49:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:49:11 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 07:49:11 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 07:49:12 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 07:51:49 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 07:51:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 07:51:49 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 07:51:53 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 07:51:53 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 07:51:54 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 07:52:28 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 07:52:28 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 07:52:29 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 07:52:29 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 07:52:29 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65fcef186f05af6a12f8c69b1521e471b61d476d340b99e46277ee57ebb1bc5f`  
		Last Modified: Wed, 02 Dec 2026 07:53:15 GMT  
		Size: 90.1 MB (90119634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:390e2bedd43f3f0f636ec48d5e49a27666918ad755fae68afe2940eb75e139c7`  
		Last Modified: Wed, 02 Dec 2026 07:53:12 GMT  
		Size: 20.4 MB (20356482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da9fbec9f049d31ee144690aab15353b018dda7d6ff2fd53e8cfd67e1c4ec221`  
		Last Modified: Wed, 02 Dec 2026 07:53:11 GMT  
		Size: 4.5 MB (4515229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd3cb78783e3ea7e08430cf7ba70e3e86e6758f51da69654bf63f6b3e302fe63`  
		Last Modified: Wed, 02 Dec 2026 07:53:15 GMT  
		Size: 77.7 MB (77705097 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:840ed30faa30e3d942afd3fb2a045627e328839cafb66293e3a18d002616225b`  
		Last Modified: Wed, 02 Dec 2026 07:53:13 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e49c0c2b04861d75ad050e6effcecac6ffb611b0d680c6920de150a4b8f25987`  
		Last Modified: Wed, 02 Dec 2026 07:53:14 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:3b0a30557ed88ee90402c16a30317c3f3db2921a5ed163f6a3147c4a3caedad0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7451971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d2b6e532fb32cd3696f4050f31e142ecce4a89a2b6f1ca6e9b1705c12d7a1e1`

```dockerfile
```

-	Layers:
	-	`sha256:b836419a46e4fb72029d55be6764cd0102fc2491fc93eac6d82dab61b940e169`  
		Last Modified: Wed, 02 Dec 2026 07:53:12 GMT  
		Size: 7.4 MB (7426360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d767ee5dd2c2630235c6e20772025617b0fc1459bd342962383f334a1c5d8c6`  
		Last Modified: Wed, 02 Dec 2026 07:53:11 GMT  
		Size: 25.6 KB (25611 bytes)  
		MIME: application/vnd.in-toto+json
