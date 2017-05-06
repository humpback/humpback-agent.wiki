Get images
---
`GET` - http://localhost:8500/dockerapi/v2/images
```javascript	
/*Response*/
{
  "Id": "dce39deae261fe3b6b67c3fbd185348ee87c714c505baefecadb407788bf2c50",
  "ParentId": "02c7a1039a3d5c2202a4db8a3cd9c09e3f7ee5513f18bb75f1783159979c3c3b",
	"RepoTags": [
    "dockerapi:latest"
  ],
  "Created": 1438758840,
  "VirtualSize": 353337635,
  "Labels": null
}
```

Get image detail info
---
`GET` - http://localhost:8500/dockerapi/v2/images/`{imageID}`
```javascript
/*Response*/
{
  "Id": "b56964f6ef63d39d50345d23ed808797f34e4007a188e71b9d397b4f2427aa77",
  ...
  "Parent": "aa7fdf353ca4477f40c269c587eb18b2a1cfbda9f5e7de4dbcc69a207099a581",
  "Created": "2015-08-06T00:39:00.284394047Z",
  ...
  "Config": {
    "Hostname": "147d80e3f549",
    "ExposedPorts": {
      "22/tcp": {},
      "5800/tcp": {}
    },
    "Env": ["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"],
    "Cmd": ["./dockerapi"],
    "Image": "aa7fdf353ca4477f40c269c587eb18b2a1cfbda9f5e7de4dbcc69a207099a581",
    "Entrypoint": null
  },
  "Architecture": "amd64",
  "VirtualSize": 353337635,
  ...
}
```

Pull image from registry
---
`POST` - http://localhost:8500/dockerapi/v2/images
```javascript	
/*Request*/
{
  "Image": "dockerapi:2.2.0"
}
```

Delete image from server
---
`DELETE` - http://localhost:8500/dockerapi/v2/images/`{imageID}`