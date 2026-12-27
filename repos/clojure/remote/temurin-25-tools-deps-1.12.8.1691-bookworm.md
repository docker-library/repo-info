## `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm`

```console
$ docker pull clojure@sha256:a3662febb33407aa430db0524f8c6744bafa598d5ab4a4cab87ae6c0d04247ad
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:7a0bccadea96cefd5656896ac6fe0d1f603a5fefa10563959572f6acb340c8bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.7 MB (219712942 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4a1a80cb9da3eb938160e0c13b802118467613c138828551b71fc33f2850d38`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:14:06 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:14:06 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:14:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:14:06 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:14:06 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:14:19 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:14:19 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:14:19 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:14:19 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:14:19 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce74196c23575fb23b635f0a253f3deebfd344bfe6b19366470c3cbce50edd23`  
		Last Modified: Sat, 26 Dec 2026 23:15:01 GMT  
		Size: 92.6 MB (92613942 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04b199d1604aa04cec2c2564bee1554c2f74352d7fa9f7b350ec749d253f4971`  
		Last Modified: Sat, 26 Dec 2026 23:15:03 GMT  
		Size: 78.6 MB (78563679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed4c3061082eddcc774b7036ca616d99b8ff389e637b0a7019a5f5bf238537d6`  
		Last Modified: Sat, 26 Dec 2026 23:15:00 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c7bdb033cd9bf456ed194f31beac41133e81bddadbcfd76187916e79fb594c5`  
		Last Modified: Sat, 26 Dec 2026 23:15:00 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:cd0805ec1362ec4b2309402168fddc761aa5c7f8f04d1603ac51702dd1570aad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7407096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd78f7ee63a7b6cf075aae71ec5becaa813bb4543b0078cd684d6a4c46cb44da`

```dockerfile
```

-	Layers:
	-	`sha256:e8b59d16a4732cc357a39737db464acdf6653ce53063234951c04e30681502a9`  
		Last Modified: Sat, 26 Dec 2026 23:15:00 GMT  
		Size: 7.4 MB (7389171 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fa24a6b62ab0d71aeec0f6e3b9905bddb98f69eaf1f1ade1d3f82474b1dc414d`  
		Last Modified: Sat, 26 Dec 2026 23:15:00 GMT  
		Size: 17.9 KB (17925 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:d8acfb29439eac7f61c7f219e93cf617c48640d46de0d8d9ebbf3115ae315227
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.5 MB (218546503 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45e6a9010be5cf70244885c50a9f24b0d9332bb088c71ca7314fab766cd0c6d5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:20:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:20:38 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:20:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:20:38 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:20:38 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:20:54 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:20:54 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:20:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:20:54 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:20:54 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08fab4bfd7d288d77bf1880af58b3ecbed001390e728a1608d63e56b66c5d65d`  
		Last Modified: Sat, 26 Dec 2026 23:22:04 GMT  
		Size: 91.6 MB (91553896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b48d6a9361a00b334ed164f2d12ac44029a462e56802afbbad7c0c274804009c`  
		Last Modified: Sat, 26 Dec 2026 23:22:04 GMT  
		Size: 78.6 MB (78559729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbd99392c3674260cb611d2ad27c1100f6f0647fd2b816a3bb105a3ec3a9c7b`  
		Last Modified: Sat, 26 Dec 2026 23:22:02 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cd8454656a30da0552051dcc929af37aac21d9df382934e78727853349259ce`  
		Last Modified: Sat, 26 Dec 2026 23:22:01 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:743a8e2d2719ce3b49454838b9cfc8ad8cc37d97c45632ade491e8531ecd1755
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7413118 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3103fec8491b73d182e826bc7d6af090b53f53ef658a5893bf3e9cd13df29b94`

```dockerfile
```

-	Layers:
	-	`sha256:a53a7d94200da8b9dd70b4a72dfe1e14ca9d54e34f1d871b804770333b841a04`  
		Last Modified: Sat, 26 Dec 2026 23:22:02 GMT  
		Size: 7.4 MB (7395003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abda9ec323ab6b58597b300dd09bd45cf13983a599a0866836f983b49f91c11e`  
		Last Modified: Sat, 26 Dec 2026 23:22:01 GMT  
		Size: 18.1 KB (18115 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:2601be79fb133c9bd59a7d9b4442b9a94b30322f79030cd54625740114904e32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **226.9 MB (226890185 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00523d69f4935c2c507f938d497f2c07a79fd1642f142b6e22c5c9194b8aecd5`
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
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 09:55:27 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:10:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:10:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:10:37 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:10:37 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:10:37 GMT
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
	-	`sha256:7a834321840a3b95f355c6db7316cf1d07cba0cc9dc18b0469fe32d3714a7745`  
		Last Modified: Sun, 27 Dec 2026 00:12:28 GMT  
		Size: 84.4 MB (84402263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d2f8ea7fc0bc19e90a02af19a7cb18436db84108ef91fb5633e40b27d967195`  
		Last Modified: Sun, 27 Dec 2026 00:12:26 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a478da9a8c7640246273956a5f9bd43c9c7c1547621bc3b44cc6b32cebc836b4`  
		Last Modified: Sun, 27 Dec 2026 00:12:26 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:a0b3764eba307d4b0666a082b8b06ae3cbf723f6e5ae8d724a69f33d9fe00412
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7393218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd82e3ced0b21cfb8d06bed6b583ee37bba409c5a8fa651e20b375521ef49097`

```dockerfile
```

-	Layers:
	-	`sha256:e2c1f54c1c5a80258b40990b4360717199a0a095e3f0d24cce5d725f2c65b3ff`  
		Last Modified: Sun, 27 Dec 2026 00:12:26 GMT  
		Size: 7.4 MB (7376162 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:060e222fbd96464992e9c4fb22d51c8a9dffe1d9e93c491510d59c8b1b0a2e66`  
		Last Modified: Sun, 27 Dec 2026 00:12:26 GMT  
		Size: 17.1 KB (17056 bytes)  
		MIME: application/vnd.in-toto+json
