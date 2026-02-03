# 1 - Listing interactions in DwCA

- Set `$REMOTES` environment variable:
```bash
export REMOTES=https:://linker.bio
```

- Get the latest preston archive:
```bash
export VERSION_ANCHOR=`preston head --remote $REMOTES`
echo $VERSION_ANCHOR
hash://sha256/9d0cf0c57081a74d5ddf89bb972b2427adef2a35e587cdd846085b3950bd6024
```

- Execute the `ls-interactions.sh`:
```
./ls-interactions.sh | gzip > interactions.tsv.gz
```


