BioJS
--------------

* logo: alternative project logo (default: github avatar)
* registryHeight: height of the registry iFrame for your first example (default: 400)
* events: Array of events that the component can send - will activate the BioJS event console

```
"biojs": {
  "logo": "",
  "registryHeight": "400",
  "events: ["event A", "event B"] 
}
```

[Parcelify](https://github.com/rotundasoftware/parcelify)
-----------

Specify css files for browserify (behaves like main for js)

```
style: "main.css"
````

[BioJS2Galaxy](https://github.com/biojs/biojs2galaxy)
------

```
"galaxy": {
  "datatypes": []
}
```


[General](https://www.npmjs.org/doc/files/package.json.html)
---------- 

* name
* version
* description
* keywords (use "biojs")
* homepage
* license
* contributors
* main
* repository

Optional
---------

* author
* bugs
* bin
* scripts
* dependencies
* devDependencies

Contributors
-------------

````
[{ "name" : "Barney Rubble"
, "email" : "b@rubble.com"
, "url" : "http://barnyrubble.tumblr.com/"
},{ "name" : "Barney Rubble 2"
, "email" : "b2@rubble.com"
, "url" : "http://barnyrubble2.tumblr.com/"
}]
````

[Snippets](https://github.com/biojs/biojs-sniper)
----------------

```
 "sniper": {
    "js": ["/build/msa.js"],
    "css": ["/css/msa.css"],
    "snippets": ["snippets"],
    "first": "msa_show_menu"
  }
````

(js resources starting with `build` will be ignored at the BioJS registry)