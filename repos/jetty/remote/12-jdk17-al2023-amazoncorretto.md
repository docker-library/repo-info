## `jetty:12-jdk17-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:1c39c7316200e9f8739f253ac112a3af8edb70c67952ebfa024a2db499d25eda
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk17-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:c36b15b78ee02c0be07040f08db486ccbbefe60404c55c6d2aef85d3da302b5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.6 MB (290631614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7569cc7bdae8e9f9f6e01469243eff610bb9e5d0044165df868e8b213ed7d07`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:07 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:07 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:07 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:07 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:07 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 09 Dec 2026 23:11:30 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 09 Dec 2026 23:11:30 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 09 Dec 2026 23:11:30 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 09 Dec 2026 23:11:30 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 09 Dec 2026 23:11:30 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 23:11:30 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 09 Dec 2026 23:11:30 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 09 Dec 2026 23:11:30 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 09 Dec 2026 23:11:30 GMT
WORKDIR /var/lib/jetty
# Wed, 09 Dec 2026 23:11:30 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 09 Dec 2026 23:11:30 GMT
USER jetty
# Wed, 09 Dec 2026 23:11:30 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 09 Dec 2026 23:11:30 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:30 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f88f13b57c70d1adf503ecb78896d5b1fbb1b555d69c7212c2251e6dd09f690`  
		Last Modified: Wed, 09 Dec 2026 22:11:28 GMT  
		Size: 157.4 MB (157428842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed48c9203f23364b143b4ac6892b9d1142ec1e4c9b696a2dfd0b46085f3b5a65`  
		Last Modified: Wed, 09 Dec 2026 23:11:51 GMT  
		Size: 78.6 MB (78577352 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:813b7b2881d46df564cdadb8eeaa205a5ffe6ef869215eb3b40e07df8c6b9bb3`  
		Last Modified: Wed, 09 Dec 2026 23:11:48 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk17-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:8216d5aa96e0cbd9a602d98e9619f62a3fec54fba278cae5b7ebf466fd611a5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8710905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:179ebcf8e96a890a365d9c0a91938050311d90db6cd9b49686d3d24cce3c4881`

```dockerfile
```

-	Layers:
	-	`sha256:d84a40823c5abd8ea7ad1e07843269351c6d1a8b29529e3d6f70cf9c565c5f12`  
		Last Modified: Wed, 09 Dec 2026 23:11:49 GMT  
		Size: 8.7 MB (8692204 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91ab541839744ec78b261ebc940d75f88522b6398e1fb73f1be33a6246bd366d`  
		Last Modified: Wed, 09 Dec 2026 23:11:48 GMT  
		Size: 18.7 KB (18701 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk17-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:e24f36655802be7db56ddbf218fb1b4251f5fd93189980cdb351937a4b48dac4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.3 MB (288293945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2842f94462bea7e9575b8a9378bc90c58b25feab38d8e27a6a7056a8f2d5960e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:48 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:48 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:10:48 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:10:48 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:48 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 09 Dec 2026 23:11:48 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 09 Dec 2026 23:11:48 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 09 Dec 2026 23:11:48 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 09 Dec 2026 23:11:48 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 09 Dec 2026 23:11:48 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 23:11:48 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 09 Dec 2026 23:11:48 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 09 Dec 2026 23:11:48 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 09 Dec 2026 23:11:48 GMT
WORKDIR /var/lib/jetty
# Wed, 09 Dec 2026 23:11:48 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 09 Dec 2026 23:11:48 GMT
USER jetty
# Wed, 09 Dec 2026 23:11:48 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 09 Dec 2026 23:11:48 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:48 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da674e4f1c06f823453d968bb3d1246c3c398d50d674f38dcae2ffa766584c90`  
		Last Modified: Wed, 09 Dec 2026 22:11:11 GMT  
		Size: 156.3 MB (156292418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba4f94eba0596e3b6950264b12f1fba8e1cc7273b09a16fdf215efe21a83f6f9`  
		Last Modified: Wed, 09 Dec 2026 23:12:10 GMT  
		Size: 78.5 MB (78513364 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81e162404eac415cd5d7e7b261ca5fb3010c0abfd16804dab50f7222725eb9a3`  
		Last Modified: Wed, 09 Dec 2026 23:12:07 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk17-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:6e77ab868b76d34362ca56265c628cadf2b7d7a1a598d3f471be3995893f844b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8710000 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b91441177ce896537265f48acef891bc613f511efb5337964bf844187ec18b01`

```dockerfile
```

-	Layers:
	-	`sha256:d9e2bde16142e46960e8cfdb94efde66d7067031442d329d92064971cd69c4b6`  
		Last Modified: Wed, 09 Dec 2026 23:12:08 GMT  
		Size: 8.7 MB (8691171 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:821b3cb2ac60095ec3245b054633ca357afa84096d5a1385c7d3ae5a029d73b4`  
		Last Modified: Wed, 09 Dec 2026 23:12:07 GMT  
		Size: 18.8 KB (18829 bytes)  
		MIME: application/vnd.in-toto+json
