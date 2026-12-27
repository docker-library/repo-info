## `clojure:temurin-25-tools-deps-1.12.8.1691-trixie-slim`

```console
$ docker pull clojure@sha256:5b49df949d8eb74884ce1296905d7698119a755c6b6f47d289b9ce6dd0b77a7e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:b5e8f24636327a3e836856e9ab927704f5e05ff6ef48434e007f0afc5eaa7812
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.1 MB (192111149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af69d1e9267c844a9549189c2cefda432dbdadf046ebcca8f9e1c7fdf34b449d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:14:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:14:38 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:14:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:14:38 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:14:38 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:14:54 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:14:54 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:14:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:14:54 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:14:54 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b77fc12493ed6b91518d33cfd338c9bdd116131a59fc3076ff77a66895f73ff`  
		Last Modified: Sat, 26 Dec 2026 23:16:01 GMT  
		Size: 92.6 MB (92613937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad7c2563b0eb0eb8a56181c77d58fd77157f147ddad4d961843b91fa77380f26`  
		Last Modified: Sat, 26 Dec 2026 23:16:01 GMT  
		Size: 69.6 MB (69565857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dde556ffbabc4fef375612bb80966d1d364c4bed70d957a38e2e31f629e18ec0`  
		Last Modified: Sat, 26 Dec 2026 23:15:58 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:717861d08ea113622f3d0b3e9ea0a296c472af53c617cdfba5aabab015f702bb`  
		Last Modified: Sat, 26 Dec 2026 23:15:58 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:bf909f1f591c740f0d737079c0049dcb282998a74861ade6693ef583374ff4f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5288361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:470e84098d1d1eae0f290dbea2189a17ecd40ba62df64ec648d6b4fb27900e74`

```dockerfile
```

-	Layers:
	-	`sha256:bb00c10916286eab4316aa712307bcc2ea7baab3e36932346a71ef4fa889a6a8`  
		Last Modified: Sat, 26 Dec 2026 23:15:58 GMT  
		Size: 5.3 MB (5271715 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:46689398205341deb5c6d9d96b66a592c5c2914dbf0cac5cb7ca290fff7200b0`  
		Last Modified: Sat, 26 Dec 2026 23:15:57 GMT  
		Size: 16.6 KB (16646 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:c56031617d5925b08427222df9c7636f9fc91a98f6f57438e16785ba7b95518e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **191.2 MB (191232482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:307696ef80438ca570650cf8414df0435b874664aef949846ae44c442d86c3d1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:21:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:21:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:21:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:21:27 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:21:27 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:21:46 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:21:46 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:21:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:21:46 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:21:46 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a808b71868b926d850e1889011ee5198ec46ba5ca917bbdbbabe4814237b0fa2`  
		Last Modified: Sat, 26 Dec 2026 23:22:37 GMT  
		Size: 91.6 MB (91553918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a37b32a78ba9e4a9a7b79d0446322a8e08ec3b1f14a54da40b66f0a6f1706ceb`  
		Last Modified: Sat, 26 Dec 2026 23:22:36 GMT  
		Size: 69.4 MB (69392728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecfd7335de6cdbe6a4c39d6852d024115b879f29c80d385e40072f9c90fd1854`  
		Last Modified: Sat, 26 Dec 2026 23:22:34 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da2d3afa21d4f4f0425db526ebbb28db1e81c03a23c49f0d5d88c1393839b3b2`  
		Last Modified: Sat, 26 Dec 2026 23:22:34 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:76284a1b66c7f3165e067bb749d357e2ba6388e59d7bba7ab8af23e5fd2dbfa5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5294314 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6b412f907dfc80e89817f542b71188d840181cde40e6e65c1ef733fd006a856`

```dockerfile
```

-	Layers:
	-	`sha256:73607639ffb007fb2526c65fa0eb4b70924873c2e88324960adda2e0d08639cf`  
		Last Modified: Sat, 26 Dec 2026 23:22:34 GMT  
		Size: 5.3 MB (5277525 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:491fad5ebd52cc70846f022890f966f9260a38bcdbc05b3e1f6eee0fc61aa394`  
		Last Modified: Sat, 26 Dec 2026 23:22:33 GMT  
		Size: 16.8 KB (16789 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:44e9fe28b4577fcf81546b02fbb01ead1cc3df4818b15e2a3175e7656c7ee413
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **198.8 MB (198843620 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d5a4e5221574b90f2075366ca7f07a9bc24cda35258d8d56d3a0dc26f18f32e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:51:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:51:14 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:51:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:51:14 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:51:15 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:16:25 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:16:25 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:16:26 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:16:26 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:16:26 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8930849975027eda0726d1c74ee6554cce4836043776677f70c497bc365cc0f4`  
		Last Modified: Sat, 19 Dec 2026 10:54:56 GMT  
		Size: 90.1 MB (90119608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:484e996def86398f38268ebd97d74aeca0a6be20b3c0f221d3d6c3f7fb3a3371`  
		Last Modified: Sun, 27 Dec 2026 00:18:10 GMT  
		Size: 75.0 MB (74984129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4c0583d80df4f651206d4ef87014b8f58cf833e211af01e4f9a1812cddedb8a`  
		Last Modified: Sun, 27 Dec 2026 00:18:08 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a4d16b3b73c1500b96ce632474f08ee4340db53f12512bb3499d31cdb5bd0d`  
		Last Modified: Sun, 27 Dec 2026 00:18:08 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:583a9f6b00f4e0743d98276a0afad0eb1d6913e0befb7d2c007b315d6f2177a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5273591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79ec8b770e3b7478d37de56862342cec75fbdb50f2de4f2fd64a058a74a612e7`

```dockerfile
```

-	Layers:
	-	`sha256:39983d1fe01f0a92b9ab2b3b6c96c16e6931647b632435690ebdcfb90339d206`  
		Last Modified: Sun, 27 Dec 2026 00:18:08 GMT  
		Size: 5.3 MB (5257837 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d57b59cb5b88d7645a1b327d3d138f471b22c7443852b3164564fc68fd3bc80e`  
		Last Modified: Sun, 27 Dec 2026 00:18:08 GMT  
		Size: 15.8 KB (15754 bytes)  
		MIME: application/vnd.in-toto+json
