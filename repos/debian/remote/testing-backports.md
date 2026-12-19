## `debian:testing-backports`

```console
$ docker pull debian@sha256:0e9c2497f14fda61e98736456257d5b317b416b147cce3db8703e7405da21ed7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `debian:testing-backports` - linux; amd64

```console
$ docker pull debian@sha256:54743c276d2a75aa8ef9e5f41f158c5279e8336b967c44b9b8897d8038726ffb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51092109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b65ded7e7b41816c2b64741bad28f221359b9cd9d97a6f053642d592ca7eefc7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:13:11 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:55b9d059d5f22708d7c975d3968ba2b8ee6d7b556301c59032c3f7c95bd8c09b`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:561e09641be3e5487f13de8147e5e25b662cdfef4c7795582c50ac41b32ceeaa`  
		Last Modified: Sat, 19 Dec 2026 02:13:18 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:75abad66dda585145c9b3251ceaaf93f3778e279edafd4e1379807a54bca6719
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3212409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8500952db7d001a1e558615a8766944c010c4999d80eb8e139868a2e7c6b1a9`

```dockerfile
```

-	Layers:
	-	`sha256:9d783cf3631388440ea34cd46fcd73863e93728bde036c5f206ebf98a2b291ce`  
		Last Modified: Sat, 19 Dec 2026 02:13:18 GMT  
		Size: 3.2 MB (3206615 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16812f305f5d148c5cb99b5af0f8baa43a930bff3eb77f59a1381949392dc3e1`  
		Last Modified: Sat, 19 Dec 2026 02:13:18 GMT  
		Size: 5.8 KB (5794 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; arm variant v7

```console
$ docker pull debian@sha256:8a8f6c4dc5ace0dfc13230e03216bed475345ece32784087bfc2c6a935a5653a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.8 MB (46761511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70a15e88484cfc800d8d5981bf7d1609edca187e35a57cb669c43ad323156ab1`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'testing' '@1795392000'
# Tue, 24 Nov 2026 04:13:37 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:3dd7461193956173d7aa0f1e409d96ca24dfbe4f117409ed915fb1374ae8a77e`  
		Last Modified: Tue, 24 Nov 2026 03:40:53 GMT  
		Size: 46.8 MB (46761289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80f4131df159840bbd243da3ddbc9a4407c36f79ce30388e0d0013b62fc181b7`  
		Last Modified: Tue, 24 Nov 2026 04:13:44 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:d7af90fcbff547f763ada03f13c0cc696fd5340d8c0ce10bcf405dc0b19fc1e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3200171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbe37cfaeac791f404606139560c292cd6a8e8c172a6eb47e7815e3fb4e3b19`

```dockerfile
```

-	Layers:
	-	`sha256:1376487aac38d41c205024f77738fc9eff5d66e878cf6d59b82c6339f8f14084`  
		Last Modified: Tue, 24 Nov 2026 04:13:44 GMT  
		Size: 3.2 MB (3194321 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac47a3a6d9ea78a376a668028f40ee9658e94771a1651fa8453c12a6e129b32`  
		Last Modified: Tue, 24 Nov 2026 04:13:43 GMT  
		Size: 5.8 KB (5850 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:8d06e4a6bf2166cd614b3a34721060d4e6a180225aa618da71222124cad2446d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50183826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7364f91de1a6c3dd34351d8568ce92fabd8bce90555da0d1407d13d0c022ca6b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:13:11 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:eccb57d130b36345664d47d9d0d5fa29118c8cc540ed128f1d263204c6595d6f`  
		Last Modified: Sat, 19 Dec 2026 01:17:36 GMT  
		Size: 50.2 MB (50183603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d732006c3199f6b60dbc95976d32e2d23e14dcc1dc0194b2b5e365a3d3bd5b99`  
		Last Modified: Sat, 19 Dec 2026 02:13:17 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:5be239f5e2da92fac772ebf57b1b42bd9c93b997c3f83f7be3cb271f26cd33d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3215432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd7e5b60edc0db0b1e3102cc557ebd3ad1dbb9434ea8b99b5da4b6865d84e492`

```dockerfile
```

-	Layers:
	-	`sha256:616d4202148c30aebace95c03cfb7b7da2b7f8c55f2e4b8980717e87bb900eab`  
		Last Modified: Sat, 19 Dec 2026 02:13:17 GMT  
		Size: 3.2 MB (3209570 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff7549d5199fdad765cd6dd81b75b790cfc275ec3c387c633610f4e279b183ae`  
		Last Modified: Sat, 19 Dec 2026 02:13:17 GMT  
		Size: 5.9 KB (5862 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; 386

```console
$ docker pull debian@sha256:373af658e98d931a34907f7371f58ab96ae4fafa536e0c9c152ba88925f9229f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.9 MB (51898720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a584fb4d24078cc78e8a2dcf4624483b6249c4a6e6c748b56e52ea75cd51dd12`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'testing' '@1795392000'
# Tue, 24 Nov 2026 04:13:35 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:129b76adac1581bcc410dbfe964f920fde30e773686ae1c2d138f0666db0b1dc`  
		Last Modified: Tue, 24 Nov 2026 03:40:51 GMT  
		Size: 51.9 MB (51898497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47bc1538f229718f6b91a71eb9db425c8633429f6a4c849f5d3fcb716843f860`  
		Last Modified: Tue, 24 Nov 2026 04:13:41 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:e1a70c21b2822ee16b9053a0fef466cc010b187be068a7b01206138f324ec17c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3195592 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1f3ac55445bc0c02da606893341a4c54a184c323f37f9b2cb232751d9406db8`

```dockerfile
```

-	Layers:
	-	`sha256:7a4168fd22ec3251a0199fcd85e7984d8a9114ac543ac5b12de82fa657307f15`  
		Last Modified: Tue, 24 Nov 2026 04:13:42 GMT  
		Size: 3.2 MB (3189815 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:779b9a521bb28d7560bd9a279d579e4ab02ad06fdca4684f2f01a9a95216cafd`  
		Last Modified: Tue, 24 Nov 2026 04:13:41 GMT  
		Size: 5.8 KB (5777 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:e3c60d11734209f968263673e0705d7a06cc4bdcc6229605f45ad5cad7356c83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.4 MB (55430960 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00446b376a19e55422becbec826ba909b5d4dfb0ae3d379d6becd5c616e39785`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'testing' '@1795392000'
# Tue, 24 Nov 2026 04:13:26 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:41fc97a0dfedf7e7f772faaf975303a5634001f6f86dc376b2fedd8ee24a8b32`  
		Last Modified: Tue, 24 Nov 2026 03:42:14 GMT  
		Size: 55.4 MB (55430737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a94259ad355fa38c830faf2de73b4807ba115fae34c9aabdd2a1cf6abff969a6`  
		Last Modified: Tue, 24 Nov 2026 04:13:39 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:f130d77ba25eb6fedc429a53a1ef8fc7956ca6de1a6f596810e426f3838e97b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3202416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:895e435987de2d6b56dd77ea01f936c23562041410948ad0f87f78d5cddb5b8e`

```dockerfile
```

-	Layers:
	-	`sha256:e71b547ef6145909d18498a7945bdc502be59cc864e1738e5c1c3f6336010887`  
		Last Modified: Tue, 24 Nov 2026 04:13:39 GMT  
		Size: 3.2 MB (3196596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1728013dc5726f588b8fb298fed5d9dcf551a3b47f9b634fdcc2cf456ca7ad93`  
		Last Modified: Tue, 24 Nov 2026 04:13:39 GMT  
		Size: 5.8 KB (5820 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; riscv64

```console
$ docker pull debian@sha256:8072643b24e6ec836bdfef14953a457493aae98bb57ef792d3b87388e156346d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.1 MB (48100768 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a698b3bfb84fe84fc21e2ac4f67ff7022ae1f770c8a75e563963326f1660bce`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'testing' '@1795392000'
# Wed, 25 Nov 2026 17:26:10 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:54a27e462a1c6a94398b395af4f639f2b4fc1ea468ad8e92218f2ff76a64c2e9`  
		Last Modified: Tue, 24 Nov 2026 03:52:02 GMT  
		Size: 48.1 MB (48100545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efeaf383d043867aa07de446b64b4f6109aa5bd4f9a0bac08ae0e0f74f999fd1`  
		Last Modified: Wed, 25 Nov 2026 17:27:20 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:29d6351aa61be8490260bb4033bfb8dbc26885d7e34e08d5e1dc9d983b48daca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3190139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09a3a43a394c96c38ea5d6ca9fb9ced1e90255926f690c26290c39d2dda11037`

```dockerfile
```

-	Layers:
	-	`sha256:fbf1d20f2e8c26a331c6fc901db5dcef9e9d50bc7c790b04a898c4af0be8a1af`  
		Last Modified: Wed, 25 Nov 2026 17:27:21 GMT  
		Size: 3.2 MB (3184319 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a99d312feb1568c55d4d8661c957941ef75f52f2868a4f87dd847405eaed192f`  
		Last Modified: Wed, 25 Nov 2026 17:27:20 GMT  
		Size: 5.8 KB (5820 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; s390x

```console
$ docker pull debian@sha256:9c1d7f73b9768f8c8d58bf0c5a99b02b555eb914ceafa5c4e0ccab7d9c747ace
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.9 MB (49863491 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a097b14160dbc9b2dc2887149f3c907252e7fee43f5dfdd8b3ef7ef54da66c35`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'testing' '@1795392000'
# Tue, 24 Nov 2026 04:11:49 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:bb3f8bf18583e80de62777884a823b287d9b32bc3ad3fe673ef8fe64a8d385d6`  
		Last Modified: Tue, 24 Nov 2026 03:39:38 GMT  
		Size: 49.9 MB (49863269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48812db0419593a232f7246c11a388e55f87eea2da6ff22d304ca94496f4c087`  
		Last Modified: Tue, 24 Nov 2026 04:12:00 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:e81612edfb06cd7df84209b97d08e685542bfb04b84bad4a3c3e177a78173ff3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3199924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6941804e1969ee3aed7921b8bff3ee906dccf5e1c96df517323459cab389739f`

```dockerfile
```

-	Layers:
	-	`sha256:3088da4890c9d0009697cab46f85f13d28d3459b57aeafe4aaa0c778dc33533d`  
		Last Modified: Tue, 24 Nov 2026 04:12:00 GMT  
		Size: 3.2 MB (3194130 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be058b150b22d23f5fc03759fcbcf4705361362c1e4340228880dfaabc9e5a11`  
		Last Modified: Tue, 24 Nov 2026 04:12:00 GMT  
		Size: 5.8 KB (5794 bytes)  
		MIME: application/vnd.in-toto+json
