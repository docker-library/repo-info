## `chronograf:alpine`

```console
$ docker pull chronograf@sha256:7bca5973cdb6d7e274c15233fc04a3d48434007afd032be5afd674b075e16eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `chronograf:alpine` - linux; amd64

```console
$ docker pull chronograf@sha256:42596109347d483bf88700ee3ca35caba6a7935c78624182397eb745abb24512
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.3 MB (66305246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e8e22267e9f557ef767a201596b01a4c93fdd242ae2d86bf2512e9393eb924f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 19:44:20 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Wed, 09 Dec 2026 19:44:21 GMT
RUN apk add --no-cache ca-certificates setpriv &&     update-ca-certificates # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:44:27 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz.asc chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     rm -f /usr/src/chronograf-*/chronograf.conf &&     chmod +x /usr/src/chronograf-*/usr/bin/* &&     cp -a /usr/src/chronograf-*/usr/bin/* /usr/bin &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S chronograf &&     adduser -S chronograf -G chronograf &&     mkdir -m 0750 -p /var/lib/chronograf &&     chown chronograf:chronograf /var/lib/chronograf # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:44:27 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:44:27 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:44:27 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:173d91f44bbff001ac440672e232dfc44a6e8d08cf84dda2f17792072e4fa11e`  
		Last Modified: Wed, 09 Dec 2026 19:44:39 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5462b0041b54a4722d96f06cf2291d2b24f3137236a9b71c56b9818f30faed1`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 293.9 KB (293856 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8d352653bb6b703e86e1ee49ccf5d845cd5bd1345248292942608d7e6e8e7fa`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 62.1 MB (62132987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:883342a45a19cc0f259c2f616cd67ede1d4c3339be57f79efe807df74efbfb94`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 12.2 KB (12239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bacb25c16811cd830fb8d0dd225884a7fd2528fc2b7fdce519b6d9558a74e388`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 11.9 KB (11898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c8a617a1d973d34ab50ee3525bde585f9b48003679419bf015f71f88c99dbf9`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 314.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:alpine` - unknown; unknown

```console
$ docker pull chronograf@sha256:6876286d6cb33e28659db8da30dc0f3830bec4085b933f3d68a528c39d9d91b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.5 KB (271534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c4779ebf37fb19dee0138adc044fe5937eb43cde68c2e377378c7d4ff21eca7`

```dockerfile
```

-	Layers:
	-	`sha256:cb666dc609adb56e8837c9503d0192aecdf59b5217490e63013ca3262d4304a7`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 253.8 KB (253770 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7cf0b4f5d750f191a8493f2607f0c1d87e7acaaf49d7a925560d28029fbd924`  
		Last Modified: Wed, 09 Dec 2026 19:44:39 GMT  
		Size: 17.8 KB (17764 bytes)  
		MIME: application/vnd.in-toto+json
