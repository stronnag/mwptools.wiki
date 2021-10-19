**mwp** povides a pseudo-map proxy that just gives you a black map. This may be useful for a number of use-cases:

* privacy
* general obstinacy
* clarity of display

This proxy is not build by default, it is necessary to build, install and configure the proxy manually.

```
cd mwptools/qproxy
make bproxy
# copy bproxy somewhere on the PATH
sudo cp broxy /usr/local/bin
# or
sudo cp broxy /usr/bin
# or, if ~/.local/bin is on $PATH
cp bproxy ~/.local/bin/
```

That was the easy bit! Now it is necessary to tell **mwp** where to find the proxy. This involves a setting and a configuration file.

First of all, ensure that the `map-sources` setting is enabled:

```
$ gsettings get org.mwptools.planner map-sources
'sources.json'
# here this set to a file sources.json (in ~/.config/mwp/)
```

if this is not set, then set it:

```
$ gsettings set org.mwptools.planner map-sources 'sources.json'
```

Now we need to edit the file `~/.config/mwp/sources.json`, there is a sample file in `mwptools/samples/sources.json `. you file needs a stanza like:
```
{
 "id": "Black",
 "name": "Black Tiles",
 "license": "(c) jh ",
 "license_uri": "http://daria.co.uk/",
 "min_zoom": 0,
 "max_zoom": 20,
 "tile_size": 256,
 "projection": "MERCATOR",
 "uri_format": "http://localhost:21319/doo/#Z#/#X#/#Y#.png",
 "spawn" : "bproxy 21319",
 "warning" : "The only user changeable part of the uri is the port number (21319) which must be consistent"
}
```
So a minimal `~/.config/mwp/sources.json` looks like:
```
{
   "sources" : [
      {
         "id": "Black",
         "name": "Black Tiles",
         "license": "(c) jh ",
         "license_uri": "http://daria.co.uk/",
         "min_zoom": 0,
         "max_zoom": 20,
         "tile_size": 256,
         "projection": "MERCATOR",
         "uri_format": "http://localhost:21319/doo/#Z#/#X#/#Y#.png",
         "spawn" : "bproxy 21319",
         "warning" : "The only user changeable part of the uri is the port number (21319) which must be consistent"
       }
   ]
}
```
On starting **mwp** you should see a new map option "Black Tiles".

![Black Map](images/black.png)
