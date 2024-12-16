# Environment

|Description| Quantity |
|---|---|
|**OS**| Ubuntu 24.04.1 LTS|
|**CPU**| 16 cores |
|**RAM**| 16Gb |
|**Disk capacity**| 256Gb |


# Installation 

## [Preston](https://github.com/bio-guoda/preston)

```sh
sudo sh -c '(curl -L https://github.com/bio-guoda/preston/releases/download/0.10.2/preston.jar) > /usr/local/bin/preston && chmod +x /usr/local/bin/preston && preston config-manpage' && preston version
```

## [Elton](https://github.com/globalbioticinteractions/elton)

```sh
sudo sh -c '(echo "#!/usr/bin/env sh" && curl -L https://github.com/globalbioticinteractions/elton/releases/download/0.13.9/elton.jar) > /usr/local/bin/elton && chmod +x /usr/local/bin/elton' && elton version
```

## BIF

```sh
git clone https://github.com/Big-Bee-Network/bif.git
```



