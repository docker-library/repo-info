## `jetty:12-jdk25-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:28ca1a512ea3e7a5e81546060d7d7c1088ea77dbd14477b4c21ab6bfd4287d76
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:5ab1dd2c94e8f0a151effa2e733036dddc497caa9f800ab4e16ba14e63cd79e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.8 MB (322848713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b00cdf3431d765e32936a7749a1893136d5e77cb3676cb8d15360d5a863f0fbf`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:09 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:09 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:09 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:09 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:09 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 09 Dec 2026 23:10:55 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 09 Dec 2026 23:10:55 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 09 Dec 2026 23:10:55 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 09 Dec 2026 23:10:55 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 09 Dec 2026 23:10:55 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 23:10:55 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 09 Dec 2026 23:10:55 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 09 Dec 2026 23:10:55 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 09 Dec 2026 23:10:55 GMT
WORKDIR /var/lib/jetty
# Wed, 09 Dec 2026 23:10:55 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 09 Dec 2026 23:10:55 GMT
USER jetty
# Wed, 09 Dec 2026 23:10:55 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 09 Dec 2026 23:10:55 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 09 Dec 2026 23:10:55 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21b2b688f6541ce9b19e57c72ee7c83431b9c9a550d9d2638d74b53458fd1e08`  
		Last Modified: Wed, 09 Dec 2026 22:12:32 GMT  
		Size: 189.6 MB (189647515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f977205c67726e0cf54e578ff3570ff0ed9733947dfdc3a6b76ac2bee63601de`  
		Last Modified: Wed, 09 Dec 2026 23:11:16 GMT  
		Size: 78.6 MB (78575777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25249ddcb087e221a59f6a6d635531adc2df7dfb6b20ab6cc01d383161534e0e`  
		Last Modified: Wed, 09 Dec 2026 23:11:14 GMT  
		Size: 1.8 KB (1845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:a89f05924eb4bd4f10b8d3f9ab97d80cc3a6404d44f52a29051ae494874d99a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8728848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c30fb01debbde2709386427415402f4208638e8d64b555f21905206014743cbf`

```dockerfile
```

-	Layers:
	-	`sha256:724129e4e0db5e4aa2a1317529a72a182b6a45bd616984447bd9e07dd01b1d69`  
		Last Modified: Wed, 09 Dec 2026 23:11:14 GMT  
		Size: 8.7 MB (8708169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3353afbefe4539c356826d5d0fec32b7954457c9feb08d6205d08773838133d9`  
		Last Modified: Wed, 09 Dec 2026 23:11:13 GMT  
		Size: 20.7 KB (20679 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:2fc9b005db44f2177572b7e99c58f8ed154cc3cc2c2a1e74bd4075e3fbc3ad1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.5 MB (319540760 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73fdb253a03dcbd0b6bfae07a3f889258003836beb8dcb038cf7dbbbb0637248`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:07 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:07 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:07 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:07 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:07 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 09 Dec 2026 23:11:05 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 09 Dec 2026 23:11:05 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 09 Dec 2026 23:11:05 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 09 Dec 2026 23:11:05 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 09 Dec 2026 23:11:05 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 23:11:05 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 09 Dec 2026 23:11:05 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 09 Dec 2026 23:11:05 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 09 Dec 2026 23:11:05 GMT
WORKDIR /var/lib/jetty
# Wed, 09 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 09 Dec 2026 23:11:05 GMT
USER jetty
# Wed, 09 Dec 2026 23:11:05 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 09 Dec 2026 23:11:05 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:05 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc25359efadc20a68b8ec462a9f34915c2c11994f09030b4367e95229d84c930`  
		Last Modified: Wed, 09 Dec 2026 22:12:33 GMT  
		Size: 187.5 MB (187535293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7da57a75c88605bfb9bf1105006240014344fa3d562d2d8542e4e4f377766ab7`  
		Last Modified: Wed, 09 Dec 2026 23:11:27 GMT  
		Size: 78.5 MB (78517303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25249ddcb087e221a59f6a6d635531adc2df7dfb6b20ab6cc01d383161534e0e`  
		Last Modified: Wed, 09 Dec 2026 23:11:14 GMT  
		Size: 1.8 KB (1845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:1d250d180806d2a0e2554d005db46953d655eaf675cb0a5c3d67ebc5735f9254
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8728101 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbb7e6ba67d76e9daa150c9c3ae8afa745df29498a08d4d7603c536be651930e`

```dockerfile
```

-	Layers:
	-	`sha256:14d9bb18b06aa447eda57dd87df0a1d897611f83c0fd50801039e7aa35a642ac`  
		Last Modified: Wed, 09 Dec 2026 23:11:25 GMT  
		Size: 8.7 MB (8707222 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:859b6e9df5f651b84cb756156df15235ad978089d10de694278a3a78bccb3bd1`  
		Last Modified: Wed, 09 Dec 2026 23:11:24 GMT  
		Size: 20.9 KB (20879 bytes)  
		MIME: application/vnd.in-toto+json
