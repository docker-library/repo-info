## `amazoncorretto:11-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:1cc3eeaf5ed2fa757c932a49e40cdc17bb33a9c0a3548d8a5b05adcb3e823d34
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:83a746a01d8e22b5d2187376ccfc10edf8ffed6a24933c842bc70e3d0b42a786
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.4 MB (217357411 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67638f26bb3abeb8e91062e943f264b3f59fb775e095eb8e6cc94d0b385d4940`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:28 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:28 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:28 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:10:28 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528e17b940f3a7b5586232edcddcd06914c83537b2cf4215d08548d716c2dcbc`  
		Last Modified: Wed, 09 Dec 2026 22:10:47 GMT  
		Size: 154.4 MB (154418857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:fcf917d1424d082dd39b0ab2e76e5a20f3d20dff2f0f2e136ebb9581d1e5f338
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5692786 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fba8c274ff9684ebc470f4d123ce46e7a2a1deb74b506264d2ed8ae0a59bd40`

```dockerfile
```

-	Layers:
	-	`sha256:f5e6e8cbdfec2360a111942b4b57ee6928e10619ede5b344c8f797e57ee3b7c0`  
		Last Modified: Wed, 09 Dec 2026 22:10:44 GMT  
		Size: 5.7 MB (5683436 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:87b291fa3142142413bed444c67d8af85e27948dafba314bd904eaff07564270`  
		Last Modified: Wed, 09 Dec 2026 22:10:43 GMT  
		Size: 9.3 KB (9350 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:8bc1c35725871c750b3c4d808d5f177a7da6615a89d34c8251a5a81724f5de24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.5 MB (211465442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac7bca3365ebc6b3fe2aa0a30735de682182590cadb22667c6e34f7d55fc3313`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:22 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:22 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:22 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:10:22 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28dc1a76c82e493e00cdecd9bafc21d5a4a9ae0bcb12b200410c4b8d3f5ab959`  
		Last Modified: Wed, 09 Dec 2026 22:10:43 GMT  
		Size: 146.7 MB (146677962 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c30718281812503c798cd7a2927d093f87ef388af20a10cb8b7dc95c354ec0c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5511335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd5384106e399891ed2326393a1b0ee68717cd8379ba5c081003698dceaf76c`

```dockerfile
```

-	Layers:
	-	`sha256:330f41cafb5a44503d803d3bab6622568c82259ee9f02595779f8113e2e3f830`  
		Last Modified: Wed, 09 Dec 2026 22:10:39 GMT  
		Size: 5.5 MB (5501904 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4429789d8e8a3e5595b4f4d08afc43cc4cf594040cd860a11cef925a721fa99c`  
		Last Modified: Wed, 09 Dec 2026 22:10:39 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json
