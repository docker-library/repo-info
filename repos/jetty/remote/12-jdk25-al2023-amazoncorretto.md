## `jetty:12-jdk25-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:731da1232ff8e36240cb3f90fd6d8662fa3a7744ef2987cda3058235eb081dde
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:6d0d2447ae8ab996294f1c596e0b9bf0a0f011f985611a33dc82f6a0d0d191ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322878790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f42d72ea3eacdf357c72b4ae9136623f5c0ef104cc202af02a3d68e0caad3ccc`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:53 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:23:53 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:23:53 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:53 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sun, 27 Dec 2026 00:11:49 GMT
ENV JETTY_VERSION=12.1.16
# Sun, 27 Dec 2026 00:11:49 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sun, 27 Dec 2026 00:11:49 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sun, 27 Dec 2026 00:11:49 GMT
ENV TMPDIR=/tmp/jetty
# Sun, 27 Dec 2026 00:11:49 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 00:11:49 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sun, 27 Dec 2026 00:11:49 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sun, 27 Dec 2026 00:11:49 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sun, 27 Dec 2026 00:11:49 GMT
WORKDIR /var/lib/jetty
# Sun, 27 Dec 2026 00:11:49 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sun, 27 Dec 2026 00:11:49 GMT
USER jetty
# Sun, 27 Dec 2026 00:11:49 GMT
EXPOSE map[8080/tcp:{}]
# Sun, 27 Dec 2026 00:11:49 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sun, 27 Dec 2026 00:11:49 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aae8c12e1210459e8b37297d885009c028da05ebe33b75062e49a61f2f986af9`  
		Last Modified: Sat, 26 Dec 2026 23:24:37 GMT  
		Size: 189.6 MB (189648030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f18b7a45e936564dc3e28ed2b8b1351adaaf5e658f537fffd7526fcafe280bd9`  
		Last Modified: Sun, 27 Dec 2026 00:12:33 GMT  
		Size: 78.6 MB (78580731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e081e5379baff2780c5607230e3126353b1049ec8f3134901182a23e5e7a5b0`  
		Last Modified: Sun, 27 Dec 2026 00:12:31 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:69df2c1c2f572b94fcbd16b6a9553e2a694f91be78c028f03e5460d67d535fd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8940444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b5b31d86f4f2c5e63c98cd5b28cf849465669fe62d2f6149c61377ee03abc8b`

```dockerfile
```

-	Layers:
	-	`sha256:14c72b881e5fe9e2804d85ce1f64a6eff1811ee83e713905f6f57ebf9c081bb3`  
		Last Modified: Sun, 27 Dec 2026 00:12:31 GMT  
		Size: 8.9 MB (8919765 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7b197a24eb7ff94785458f1a549d12875ba5ad3f233704b0d955c0b504ef25b`  
		Last Modified: Sun, 27 Dec 2026 00:12:31 GMT  
		Size: 20.7 KB (20679 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:3f0e26539529b1d3a203e33ae411a88b9c9b53d8205faf9be17e320825f47bd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.6 MB (319568533 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95376e738a7609d856f133f15b9edcbe07068159ecd0990f23f303fd7868e56`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:35 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:30:35 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:30:35 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:35 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sun, 27 Dec 2026 00:11:37 GMT
ENV JETTY_VERSION=12.1.16
# Sun, 27 Dec 2026 00:11:37 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sun, 27 Dec 2026 00:11:37 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sun, 27 Dec 2026 00:11:37 GMT
ENV TMPDIR=/tmp/jetty
# Sun, 27 Dec 2026 00:11:37 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 00:11:37 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sun, 27 Dec 2026 00:11:37 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sun, 27 Dec 2026 00:11:37 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sun, 27 Dec 2026 00:11:37 GMT
WORKDIR /var/lib/jetty
# Sun, 27 Dec 2026 00:11:37 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sun, 27 Dec 2026 00:11:37 GMT
USER jetty
# Sun, 27 Dec 2026 00:11:37 GMT
EXPOSE map[8080/tcp:{}]
# Sun, 27 Dec 2026 00:11:37 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sun, 27 Dec 2026 00:11:37 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f04510587286cbc36765bb67cf6a534757ae03aa852bc0e771b12a75620649f3`  
		Last Modified: Sat, 26 Dec 2026 23:31:24 GMT  
		Size: 187.5 MB (187536189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f06ecdd7c89657e0f2486fbb1688d15cb20a6214e24efb2664277c5925ae689`  
		Last Modified: Sun, 27 Dec 2026 00:12:24 GMT  
		Size: 78.5 MB (78518841 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c50e860509eef0f5bc5399a1bb89fd6b11959944d0daef0ce66a2202c07e25ed`  
		Last Modified: Sun, 27 Dec 2026 00:12:22 GMT  
		Size: 1.8 KB (1845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:aa3e6922ce04ed12ba3f5f80c48c2c515208a43e7e28ab09f281b5630beeb2f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8939695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a58ff8738ac8723b8a30ff00636e2d22a252cc9f51678d297f919cad3fd8f5a1`

```dockerfile
```

-	Layers:
	-	`sha256:f0b06b151a5907bb90b66370a8e89f045692aab2bc6d2200dcbe5ea7698de09f`  
		Last Modified: Sun, 27 Dec 2026 00:12:22 GMT  
		Size: 8.9 MB (8918818 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3101c93902ebfde038df368cfea5a0ea158a2e588163f8a40466eeac324d07b`  
		Last Modified: Sun, 27 Dec 2026 00:12:22 GMT  
		Size: 20.9 KB (20877 bytes)  
		MIME: application/vnd.in-toto+json
